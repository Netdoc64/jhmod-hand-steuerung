# jhmod-hand-steuerung

Handsteuerung („Jarvis“) als JHMOD-Modul: Der Host liefert erkannte Hand-Landmarks (21 Punkte je Hand), das
Modul filtert sie, erkennt Gesten und ruft dafür freigegebene Eingabe-Werkzeuge des Hosts (Cursor, Klick,
Ziehen, Scrollen, ausgewählte Systemaktionen). Das Modul sieht nie ein Kamerabild und hat keinen eigenen Zugriff
auf Kamera, Maus oder Windows.

Gebaut mit dem [JHMOD-SDK](https://github.com/Netdoc64/jhmod-sdk) (`jhmod-modul`, ABI 4, `wasm32-unknown-unknown`).

**Stand:** Planung. Architektur, Ereignisschema, Zustandsautomat, Ansicht, Tests und offene Entscheidungen
stehen in [PLAN.md](PLAN.md). Code folgt nach Freigabe des Plans.

## Lizenz

Wahlweise unter einer dieser Lizenzen:

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE))
- MIT-Lizenz ([LICENSE-MIT](LICENSE-MIT))

Beiträge, die zur Aufnahme eingereicht werden, stehen ohne ausdrückliche andere Angabe unter beiden Lizenzen
(wie in der Apache-2.0-Lizenz beschrieben), ohne weitere Bedingungen.
