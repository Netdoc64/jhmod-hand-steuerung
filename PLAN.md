# PLAN: `jhmod-hand-steuerung` – „Jarvis“-Handsteuerung als JHMOD-Modul

Stand: 07.12.2026 · Status: **Entwurf**, E1 entschieden und P0 erledigt (`strom` im SDK) · Kein Produktionscode.

Grundlage: öffentliches SDK [Netdoc64/jhmod-sdk](https://github.com/Netdoc64/jhmod-sdk) @ `baf9d37`
(`docs/ABI3.md`, `docs/ANSICHT.md`, `jhmod-modul/vertrag.json`, `VERSIONIERUNG.md`, `vorlage/`,
`beispiele/zaehler/`, `werkzeuge/wasm-pruefen.mjs`). Ein Repo `Netdoc64/jhmod-hand-steuerung` existiert noch
nicht; dieser Plan legt seine Struktur fest.

---

## 0. Befunde aus dem SDK, die den Plan bestimmen

| # | Befund | Quelle | Folge für das Modul |
|---|---|---|---|
| B1 | Es gibt **keine Ereignisart für Sensordaten**. Der Vertrag kennt nur `start`, `takt`, `zeitplan`, `halt`, `knopf`, `eingabe`, `formular`. | `vertrag.json` → `ereignisse` | Landmarks brauchen eine Ereignisart. Entschieden und im SDK: **allgemeine Art `strom`** (`quelle`, `v`, `daten`, Vertrag `stromEreignisse`), gelesen mit `strom::Strom::aus(&e)`. Quelle `hand` gehört dem Host und diesem Modul. |
| B2 | Unbekannte Arten kommen als `Ereignis::Anderes(Value)` samt vollem JSON an. | `lib.rs` `Ereignis::aus_json` | Übergangsweise lesbar, aber gegen den Vertrag („ignorieren“); ein vertragstreuer Host sendet sie nicht. Nur für den Prototyp. |
| B3 | `takt` kommt alle **3 s** und nur bei sichtbarer Ansicht. | `grenzen.taktSekunden` | Pull per Werkzeug auf `takt` ist für einen Cursor (30–60 Hz) unbrauchbar → Push vom Host ist Pflicht. |
| B4 | Das Modul hat **keine Uhr**. | Importe: nur `rufen`, `antwort`, `speicher_*`, `http` | Jeder Zeitbezug (Filter-`dt`, Debounce, Halten-Dauer) kommt aus `t_ms` im Ereignis. Vorteil: voll deterministisch testbar. |
| B5 | Nach **jedem** Ereignis baut das Makro die ganze Ansicht neu (`Modul::ansicht().json()`). | `jhmod_modul!` | Bei 30 Hz 30 Ansichten/s → Ansicht klein halten, Werte runden; Host sollte das Neuzeichnen drosseln (siehe E4). |
| B6 | Grenzen je Ereignis: 40 Rufe, 64 KiB Ereignis, 128 KiB Ansicht, Treibstoff 4·10⁸. | `grenzen` | Ein Frame (≈ 0,7 KiB je Hand) und 1–3 Rufe je Frame liegen weit darunter. |
| B7 | Nach einer **Falle** nimmt die Sitzung nichts mehr an. | `ABI3.md` „Grenzen“ | Hält das Modul gerade die Maustaste gedrückt, bleibt sie gedrückt → **Host-Watchdog muss loslassen**, nicht das Modul. |
| B8 | `speicher` (ABI 4) bleibt über Neustarts. | `speicher.rs` | Kalibrierung und Parameter dort ablegen. |
| B9 | `wasm-pruefen.mjs` stellte nur `jhmod.rufen`/`antwort` bereit. | `werkzeuge/wasm-pruefen.mjs` | **Erledigt**: Ersatz für `speicher_*` und `http`, dazu ein Probe-Ereignis `strom` einer unbekannten Quelle. |
| B10 | `jhmod-modul` ist **nicht auf crates.io** („crate does not exist“). | crates.io-API, `CHANGELOG.md` | `jhmod-modul = "4"` aus der Vorlage löst nicht auf → vorerst Git-Abhängigkeit auf einen Tag. |
| B11 | Schalter der Ansicht **nie für Rechte**; Rechte stellt nur der Host. | `ANSICHT.md` | „Steuerung erlauben“ ist eine Host-Freigabe (Mensch), kein Modul-Schalter. Das Modul hat nur „Pause“. |
| B12 | Stil `gefahr` meldet erst nach Nachfrage. | `ANSICHT.md` | Pause/Not-Aus **nicht** als `gefahr` – sie muss sofort wirken. |

---

## 1. Architektur: Host vs. Wasm-Sandbox

```
┌──────────────────────── Windows-Host (nativ, vertrauenswürdig) ──────────────────────────┐
│  Kamera ─► Hand-Erkennung (z. B. MediaPipe Hands) ─► Rahmen {t_ms, 21×(x,y,z), Konfidenz} │
│                                                     │                                    │
│                                       Ereignis {"art":"strom","quelle":"hand"} (~30 Hz)  │
│                                                     ▼                                    │
│   ┌──────────── JHMOD-Modul-Host ─────────────┐   ┌──── Wasm-Sandbox (dieses Repo) ────┐  │
│   │ Freigabe-Eintrag (Mensch), Grenzen,        │◄─►│ Parser → Filter → Merkmale →       │  │
│   │ Werkzeug-Abweisung, Ansicht rendern        │   │ Gesten → Zustandsautomat → Aktionen│  │
│   └───────────────────────────────────────────┘   │ Ansicht (JSON)                     │  │
│                     ▲ werkzeug("eingabe_…")         └────────────────────────────────────┘  │
│                     │                                                                    │
│  Eingabe-Aktor (SendInput) + Sicherungen: Not-Aus-Hotkey, Watchdog, Ratenbremse,         │
│  Aktions-Allowlist, Bildschirmrand-Klemme, sichtbarer Indikator                          │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

**Regel:** Alles mit Hardware, Bildern oder Windows-API liegt im Host. Das Modul sieht **nie ein Kamerabild**,
nur 21 Punkte je Hand. Es kennt keine Pixel und keine Tastencodes, sondern normierte Koordinaten und
**Aktions-IDs**, die der Host auf eine Allowlist abbildet.

### 1.1 Eingehend: Ereignis `strom`, Quelle `hand`, Fassung `v: 1`

Das SDK liefert den Wert als `Ereignis::Anderes`; `jhmod_modul::strom::Strom::aus(&e)` gibt `Strom { quelle, v, daten }`
(wie `medien::Medienereignis::aus`, damit kein `match` bricht). Das SDK prüft `daten` nicht; welche Quellen ein
Modul bekommt, legt der Freigabe-Eintrag fest. Das Schema von `daten` gehört der Quelle und steht hier.

```json
{
  "art": "strom",
  "quelle": "hand",
  "v": 1,
  "daten": {
  "seq": 18234,
  "t_ms": 5123456,
  "kamera": { "fps": 30, "spiegel": true, "seitenverhaeltnis": 1.7778 },
  "haende": [
    {
      "seite": "rechts",
      "konfidenz": 0.97,
      "punkte": [[0.512, 0.633, 0.0], [0.488, 0.601, -0.021], "… 21 Einträge …"],
      "sichtbar": [0.99, 0.98, "… optional, 21 Werte …"]
    }
  ]
  }
}
```

Felder unten liegen in `daten`. Eine unbekannte `quelle` oder ein `v` ≠ 1 wird verworfen und in der Diagnose
gezählt.

| Feld | Typ | Bedeutung / Regel |
|---|---|---|
| `seq` | u64 | streng steigend; Lücken = verworfene Frames (für Diagnose) |
| `t_ms` | u64 | monotone Host-Uhr (nicht Wanduhr); einzige Zeitquelle des Moduls |
| `kamera.spiegel` | bool | Bild bereits gespiegelt (Selfie-Ansicht) – Modul spiegelt dann nicht erneut |
| `kamera.seitenverhaeltnis` | f32 | für isotrope Abstände (x und y sind sonst unterschiedlich skaliert) |
| `haende` | Liste, 0–2 | leer = keine Hand im Bild (wichtig für „Hand verloren“) |
| `seite` | `links`/`rechts` | Händigkeit aus Sicht der Person |
| `konfidenz` | 0..1 | Erkennungs-Konfidenz der Hand |
| `punkte` | 21 × [x, y, z] | MediaPipe-Reihenfolge (0 Handgelenk … 4 Daumenspitze, 8 Zeigefingerspitze, 12 Mittelfinger, 16 Ring, 20 kleiner Finger); x, y ∈ [0, 1] Bildkoordinaten, z relativ zum Handgelenk |
| `sichtbar` | optional, 21 × 0..1 | Sichtbarkeit je Punkt |

Validierung im Modul (verwirft den Frame, nie Panik): genau 21 Punkte, alle endlich, x/y in [−0,2; 1,2],
`t_ms` nicht rückwärts, Ereignis ≤ 4 KiB. Ungültige Frames zählen nur in der Diagnose.

Kann der Host keine Frames liefern, schickt er auf derselben Quelle
`{"art":"strom","quelle":"hand","v":1,"daten":{"status":"bereit|fehlt|belegt|aus","grund":"…"}}` für die Anzeige.

### 1.2 Ausgehend: Host-Werkzeuge

Namen sind Vorschlag; der Host gibt jedes einzeln im Freigabe-Eintrag frei.

| Werkzeug | Argumente | Wirkung im Host | Sicherung im Host |
|---|---|---|---|
| `eingabe_zeiger` | `{"x":0.41,"y":0.72}` normiert auf den Zielbildschirm | Cursor absolut setzen | Klemme an Bildschirmrand, max. Rate 120/s |
| `eingabe_maustaste` | `{"taste":"links\|rechts\|mitte","aktion":"druecken\|loesen\|klick\|doppelklick"}` | Klick/Drag | Watchdog: gedrückte Taste wird gelöst, wenn > 400 ms kein `hand`-Frame verarbeitet wurde oder die Sitzung fällt |
| `eingabe_rad` | `{"dy":-2,"dx":0}` in Rasten | Scrollen | max. 20 Rasten/s |
| `eingabe_aktion` | `{"id":"zurueck"}` | Hotkey/Systemaktion aus **Host-Allowlist** (z. B. `zurueck`, `vor`, `fenster_wechseln`, `lautstaerke_plus`) | keine freien Tastenkürzel; nie Strg+Alt+Entf, Win+R, Ausführen |
| `eingabe_loslassen` | `{}` | alle gehaltenen Tasten lösen | immer erlaubt, auch ohne Freigabe der anderen |
| `eingabe_bildschirm` | `{}` → `{"breite":…, "hoehe":…, "dpi":…}` | Zielbildschirm erfragen | nur lesend |

Abgewiesene Rufe (`Antwort::Abgewiesen`) führen zu **automatischer Pause** mit Anzeige von `message — next`
(SDK-Idiom aus `beispiele/zaehler`), statt 30-mal pro Sekunde erneut zu scheitern.

Die Eingabe-Werkzeuge gehören zur Rechte-Klasse: wer sie im Host einführt oder freigibt, ist ein Mensch.

---

## 2. Signalverarbeitung

Pipeline je Frame (rein, ohne Werkzeugrufe):

| Stufe | Was | Parameter (Start) |
|---|---|---|
| 1 Auswahl | Steuerhand wählen (eingestellte Seite, sonst höchste Konfidenz); Konfidenz < 0,6 → wie „keine Hand“ | `konfidenz_min` |
| 2 Normierung | x mit Seitenverhältnis strecken; **Handmaß** = Abstand Handgelenk(0)–Mittelfinger-MCP(9); alle Abstände durch Handmaß → unabhängig von Kameraabstand | – |
| 3 Steuerpunkt | **nicht** die Zeigefingerspitze (wandert beim Pinch), sondern Mittel aus Punkten 0, 5, 9 (Handballen) plus Zeigerversatz | Gewichte |
| 4 Filter Cursor | **One-Euro-Filter** auf x/y mit `dt` aus `t_ms`; bei Lücke > 200 ms Filter zurücksetzen | `min_cutoff` 1,0 Hz, `beta` 0,007, `d_cutoff` 1,0 |
| 5 Aktivbereich | Rechteck aus der Kalibrierung (z. B. mittlere 60 % des Bildes) → [0,1]² des Bildschirms, mit Rand-Klemme | `bereich` |
| 6 Totzone | Bewegung < 0,15 % Bildschirm bei Stillstand ignorieren (Klickpräzision) | `totzone` |
| 7 Merkmale | Pinch-Verhältnis d(4,8)/Handmaß, d(4,12)/Handmaß; Finger gestreckt/gebeugt je Finger (Winkel PIP); Handflächen-Geschwindigkeit | – |
| 8 Glättung Merkmale | EMA auf Pinch-Verhältnisse | α 0,5 |

**Pinch-Einfrieren:** Beim Übergang in „Pinch-Kandidat“ wird der Cursor 120 ms eingefroren, damit der Klick
dort landet, wo gezielt wurde (klassischer Drift beim Zusammenführen der Finger).

---

## 3. Gesten und Zustandsautomat

### 3.1 Gesten (pro Frame, mit Hysterese)

| Geste | Erkennung | Hysterese / Entprellung |
|---|---|---|
| Pinch links | Daumen–Zeigefinger-Verhältnis | zu < 0,25, auf > 0,40; 60 ms stabil |
| Pinch rechts | Daumen–Mittelfinger-Verhältnis, Zeigefinger gestreckt | wie oben, 80 ms |
| Zwei-Finger (Scroll) | Zeige- + Mittelfinger gestreckt, Ring + kleiner gebeugt | 100 ms stabil |
| Offene Hand | alle fünf gestreckt, Handfläche zur Kamera | 100 ms stabil |
| Faust | alle gebeugt | 100 ms stabil |
| Wischen | offene Hand, horizontale Geschwindigkeit > 2,5 Handmaß/s über ≥ 120 ms | Abklingzeit 800 ms |

### 3.2 Zustände

| Zustand | Bedeutung | Aktionen beim Eintritt / währenddessen |
|---|---|---|
| `Pause` | vom Menschen angehalten (Knopf) oder nach Abweisung | Eintritt: `eingabe_loslassen` |
| `Inaktiv` | läuft, aber nicht scharf; wartet auf Aktivierungsgeste | keine |
| `Aktivierung` | offene Hand wird gehalten (Fortschritt 0–100 %) | keine; nach 1 000 ms → `Zeigen` |
| `Zeigen` | Cursor folgt | `eingabe_zeiger` (nur bei Änderung > Totzone) |
| `PinchKandidat` | Pinch erkannt, noch nicht entschieden | Cursor eingefroren |
| `Ziehen` | Pinch > 250 ms gehalten **oder** Bewegung > 1,5 % | Eintritt: `druecken`; Bewegung: `eingabe_zeiger`; Austritt: `loesen` |
| `Scrollen` | Zwei-Finger-Geste | vertikale Verschiebung → `eingabe_rad` mit Akkumulator (Rest bleibt) |
| `Deaktivierung` | Faust gehalten | nach 1 000 ms → `Inaktiv` |
| `HandVerloren` | keine gültige Hand | > 300 ms → `eingabe_loslassen`, zurück nach `Inaktiv` (nicht `Zeigen`) |

Übergänge (Auszug):

| Von | Auslöser | Nach | Ausgabe |
|---|---|---|---|
| `Inaktiv` | offene Hand stabil | `Aktivierung` | – |
| `Aktivierung` | 1 000 ms gehalten | `Zeigen` | – |
| `Aktivierung` | Geste abgebrochen | `Inaktiv` | – |
| `Zeigen` | Pinch links zu | `PinchKandidat` | – |
| `PinchKandidat` | Pinch auf vor 250 ms, Weg < 1,5 % | `Zeigen` | `klick` (oder `doppelklick`, wenn < 400 ms nach letztem Klick) |
| `PinchKandidat` | 250 ms oder Weg ≥ 1,5 % | `Ziehen` | `druecken` |
| `Ziehen` | Pinch auf | `Zeigen` | `loesen` |
| `Zeigen` | Pinch rechts | `Zeigen` | `klick rechts` |
| `Zeigen` | Zwei-Finger stabil | `Scrollen` | – |
| `Scrollen` | Geste endet | `Zeigen` | – |
| `Zeigen` | Wischen | `Zeigen` | `eingabe_aktion zurueck/vor` |
| `Zeigen` | Faust stabil | `Deaktivierung` | – |
| jeder | `halt`, Knopf `pause` | `Pause` | `eingabe_loslassen` |

**Invarianten** (werden getestet):
1. Jedes `druecken` hat genau ein `loesen` – auch bei Hand verloren, Pause, `halt`, ungültigen Frames.
2. Aus `Inaktiv`/`Pause` geht nie eine Eingabeaktion außer `eingabe_loslassen` hinaus.
3. Höchstens ein Klick je Pinch-Zyklus.

---

## 4. Modulstruktur (Rust, `wasm32-unknown-unknown`)

```
jhmod-hand-steuerung/
├─ Cargo.toml            # cdylib + rlib, jhmod-modul (Git-Tag bis crates.io), profile.release wie Vorlage
├─ rustfmt.toml          # aus der Vorlage
├─ src/
│  ├─ lib.rs             # HandSteuerung: impl Modul, jhmod_modul!(…) – nur Verdrahtung
│  ├─ rahmen.rs          # Ereignis `strom`/`hand` lesen + validieren → Rahmen
│  ├─ filter.rs          # OneEuro, Ema (rein, f32)
│  ├─ merkmale.rs        # Handmaß, Pinch-Verhältnisse, Finger gestreckt
│  ├─ gesten.rs          # Gestenklassifikator mit Hysterese/Entprellung
│  ├─ zustand.rs         # Automat: schritt(&Rahmen) -> Vec<Aktion>  (rein, kein Werkzeugruf)
│  ├─ aktor.rs           # Aktion -> werkzeug(...); Abweisung -> Pause + Meldung
│  ├─ einstellungen.rs   # Parameter, Grenzen der Werte, speicher lesen/schreiben (JSON)
│  ├─ kalibrierung.rs    # Ablauf Ecken + Pinch-Probe
│  └─ ansicht.rs         # Ansicht bauen (Fassung 1, kein graph)
├─ tests/
│  ├─ szenen/mod.rs      # synthetischer Handgenerator + Rauschen (eigener xorshift, fester Seed)
│  ├─ filter.rs  gesten.rs  automat.rs  fehlalarm.rs  ansicht.rs  aktor.rs
│  └─ aufnahmen/*.jsonl  # echte Landmark-Folgen (nur Punkte, kein Bild) für Replay
└─ werkzeuge/szene-abspielen.mjs   # spielt .jsonl gegen das gebaute .wasm (Budget, Ruf-Zahl)
```

Kern-Trennung: `zustand::Automat::schritt` ist eine **reine Funktion** von (Zustand, Rahmen, Einstellungen) auf
(neuer Zustand, Aktionen). `aktor` ist die einzige Stelle mit `werkzeug(...)`. Dadurch laufen alle Gesten-Tests
ohne `ersatz`, und die Aktor-Tests prüfen nur die Abbildung auf Werkzeugrufe (mit `ersatz::setzen`).

Keine weiteren Abhängigkeiten außer `jhmod-modul` (bringt `serde_json`). `f32` überall; keine `std::time`.

---

## 5. Modul-Ansicht (ANSICHT v1)

Nur der Wortschatz aus `vertrag.json`; IDs eindeutig; Zahlen gerundet (Konfidenz auf 0,01, Rate ganzzahlig),
damit die Ansicht pro Frame möglichst gleich bleibt.

| Bereich | Element | ID | Inhalt / Ereignis |
|---|---|---|---|
| leiste | `knopf` haupt | `pause` / `fortsetzen` | sofort, ohne Nachfrage |
| leiste | `knopf` | `kalibrieren` | öffnet Dialog |
| leiste | `schalter` | `nur-zeigen` | Klicks/Drag/Scroll aus, nur Cursor (Funktion, kein Recht) |
| leiste | `auswahl` | `hand` | `rechts` / `links` / `beliebig` |
| inhalt | `hinweis` | – | Zustandssatz mit Ton: `ok` scharf, `info` inaktiv, `warnung` Hand verloren, `fehler` Kamera fehlt/Abweisung (mit `next`) |
| inhalt | `kachel` | `status` | Marken: Modus (`Zeigen`, `Ziehen` …), Geste; Fakten: Konfidenz, Bildrate, Frames verworfen, Pinch-Verhältnis, Aktivierung % |
| inhalt | `gruppe` | `einstellungen` | `formular` `parameter`: `bereich` Empfindlichkeit 1–10 (→ `min_cutoff`/`beta`), `bereich` Glättung, `zahl` Pinch-Schwelle zu/auf, `bereich` Aktivbereich %, `bereich` Scroll-Tempo; Knöpfe `speichern` (haupt), `standard` (gefahr, Nachfrage „Alle Werte zurücksetzen?“) |
| inhalt | `gruppe` (zu) | `diagnose` | letzte Übergänge, verworfene Frames nach Grund, letzte Werkzeug-Abweisung |
| dialog | – | – | Kalibrierung: Schrittanzeige „Hand oben links zeigen und offen halten (1 s)“ → 4 Ecken → „3× pinchen“; Knöpfe `kal-weiter`, `kal-abbrechen` |

Während der Kalibrierung gehen keine Eingabeaktionen hinaus. Ergebnis und Parameter landen im `speicher` unter
`einstellungen.v1` (JSON, < 2 KiB).

---

## 6. Test- und Qualitätsstrategie

### 6.1 Deterministische Szenen

`tests/szenen` erzeugt Rahmen aus parametrischen Posen (offen, Faust, Pinch-Grad 0..1, Zwei-Finger) entlang
Bahnen, mit festem Seed für: Gaußsches Rauschen (σ einstellbar), Ausreißer, Konfidenz-Einbrüche, Frame-Lücken,
schwankende Bildrate (20–60 Hz).

| Testfall | Erwartung |
|---|---|
| Filter: Sprungantwort | erreicht 90 % in ≤ 150 ms |
| Filter: Jitter σ = 0,004 bei Stillstand | Cursor-Streuung ≤ 25 % des Eingangs, keine `eingabe_zeiger`-Rufe innerhalb der Totzone |
| Filter: Lücke 500 ms | Reset, kein Sprung-Artefakt |
| Hysterese: Pinch-Verhältnis pendelt um 0,30 ± 0,04 | 0 Klicks |
| Pinch sauber (zu 150 ms, auf) | genau 1 Klick, Cursor-Abweichung ≤ 0,3 % |
| Pinch gehalten 600 ms mit Bewegung | 1 × `druecken`, n × Zeiger, 1 × `loesen` |
| Hand verloren mitten im Ziehen | `loesen` innerhalb 300 ms Modulzeit |
| `halt` / `pause` im Ziehen | sofort `eingabe_loslassen` |
| Fehlalarm: 120 s „natürliche“ Bewegung (Winken, Kratzen, Tastatur-Hände) | 0 Klicks, 0 Aktivierungen |
| Aktivierung 900 ms gehalten | bleibt `Inaktiv` |
| Wischen zweimal in 500 ms | genau 1 Aktion (Abklingzeit) |
| Parser: 20 Punkte, NaN, ∞, x = 5, `t_ms` rückwärts, 70 KiB | Frame verworfen, Zähler steigt, keine Panik |
| Abweisung `eingabe_zeiger` | Zustand `Pause`, Hinweis zeigt `message — next`, kein weiterer Ruf |
| Ansicht | jedes Element/Feld in `vertrag.json`, IDs eindeutig, ≤ `ansichtMaxBytes`, Golden-JSON (Muster `JHMOD_BEISPIEL_NEU`) |
| Einstellungen | Rundreise über `speicher`-Ersatz; kaputter Wert → Standardwerte + Hinweis |

Invarianten aus 3.2 zusätzlich als Zufallstest über 1 000 Szenen mit festem Seed (kein `proptest` nötig).

### 6.2 Replay echter Aufnahmen

Host-Funktion „Aufnahme“ schreibt Frames als JSONL (nur Punkte). Ein paar beschriftete Aufnahmen
(Klick, Drag, Scroll, Fehlalarm) kommen nach `tests/aufnahmen/` und laufen in `cargo test`;
`werkzeuge/szene-abspielen.mjs` spielt sie gegen das gebaute `.wasm` und meldet Rufe je Frame und Ansichtsgröße.

### 6.3 Verbindliche Prüfungen (lokal und CI)

```powershell
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo build --release --target wasm32-unknown-unknown
node <jhmod-sdk>\werkzeuge\wasm-pruefen.mjs target\wasm32-unknown-unknown\release\jhmod_hand_steuerung.wasm
```

CI: die Vorlage `vorlage/.github/workflows/ci.yml` plus ein Schritt, der `jhmod-sdk` am selben Tag auscheckt und
`wasm-pruefen.mjs` laufen lässt. Voraussetzung ist der SDK-Fix aus B9.

---

## 7. Phasen

| Phase | Inhalt | Repo | Ergebnis |
|---|---|---|---|
| P0 | Ereignis `strom` im Vertrag (`stromEreignisse`), Modul `strom`, Doku; `wasm-pruefen.mjs` mit Ersatz für alle Importe und `strom`-Probe | SDK-Arbeitskopie (Netdoc64/BotBrowser#301), gespiegelt nach `jhmod-sdk` (#2) | **erledigt** |
| P1 | Modul-Gerüst aus Vorlage, `rahmen`, `filter`, `merkmale`, `gesten`, `zustand` + Szenen-Tests | `jhmod-hand-steuerung` | Kern grün, ohne Host |
| P2 | `aktor`, `einstellungen`, `kalibrierung`, `ansicht` + Tests, `szene-abspielen.mjs` | `jhmod-hand-steuerung` | baubares `.wasm`, alle Prüfungen grün |
| P3a | Zustellung von `strom` im Modul-Host: Freigabe je Quelle im Freigabe-Eintrag (nur Mensch), auch ohne Ansicht, neuester Wert gewinnt; Eintrag `nochNichtImHost.strom` im Drift-Test entfernen | Host-Patch (BotBrowser) | Host sendet `strom` |
| P3b | Landmark-Quelle `hand`, Eingabe-Werkzeuge mit Sicherungen | Launcher/Host (Klasse Rechte → Mensch merged) | Ende-zu-Ende |
| P4 | Aufnahmen sammeln, Parameter abstimmen, Latenz messen (Ziel < 60 ms Kamera→Cursor) | beide | abgestimmte Standards |

---

## 8. Offene Design-Entscheidungen

| # | Frage | Optionen | Empfehlung |
|---|---|---|---|
| E1 | Wie kommen Landmarks ins Modul? | a) allgemeine Art `strom` im SDK · b) spezifische Art `hand` · c) `Ereignis::Anderes` · d) Pull auf `takt` | **Entschieden 07.12.: a** |
| E2 | Welcher Prozess ist der Host? | a) Launcher (nativ, Windows) · b) Browser-Modul-Host | **a**: Kamera und `SendInput` sind Desktop-Sachen; der Browser-Host ist auf Profile/Netz zugeschnitten. Muss geklärt werden, bevor P3 startet. |
| E3 | Landmark-Erkennung im Host | MediaPipe Hands (Python/C++), ONNX-Modell in Rust, WinML | MediaPipe für P3/P4 (bewährt, 21 Punkte nativ); später ONNX, wenn ein Python-Laufzeitpaket stört |
| E4 | Ansicht bei 30 Hz | a) Host zeichnet nur bei Änderung neu · b) Host schickt Frames gebündelt (z. B. 3 Frames je Ereignis) · c) beides | **a**; b erhöht Latenz um ~66 ms |
| E5 | Cursor absolut oder relativ? | absolut (Aktivbereich → Bildschirm) · relativ (Trackpad-artig, mit „Kupplung“) | absolut als Standard, relativ als spätere Einstellung |
| E6 | Klick beim Schließen oder beim Öffnen des Pinch? | Schließen (schneller) · Öffnen (sicherer, erlaubt Unterscheidung Klick/Drag) | **Öffnen**, wie in 3.2 |
| E7 | Aktivierungsgeste | offene Hand 1 s · Daumen hoch · nur Knopf | offene Hand 1 s, Faust 1 s aus; Knopf immer zusätzlich |
| E8 | Welche Systemaktionen kommen auf die Allowlist? | `zurueck`, `vor`, `fenster_wechseln`, `lautstaerke_±`, `medien_play` … | erst nur `zurueck`/`vor`; mehr nach Bedarf, Liste als Datendatei im Host |
| E9 | Mehrere Bildschirme | nur Hauptbildschirm · wählbar · ganze virtuelle Fläche | Hauptbildschirm in P3, wählbar später |
| E10 | Abhängigkeit `jhmod-modul` | Git · crates.io nach Veröffentlichung | `jhmod-modul = { git = "https://github.com/Netdoc64/jhmod-sdk", version = "4" }`, Umstieg nach `cargo publish` |
| E11 | Aufnahmen im Repo | ja (nur Punkte) · nein | ja, kurz und beschriftet; Landmarks sind kein Bild, aber körperbezogen → nur eigene, freiwillige Aufnahmen |
