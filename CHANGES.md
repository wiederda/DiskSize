# Technische Änderungen

## Scan und Oberfläche

- Der Scanner summiert Dateigrößen direkt beim Lesen eines Ordners. Parallel verarbeitet werden die Unterordner.
- Die Fortschrittszahl der Dateien wird je Verzeichnis gesammelt aktualisiert.
- Gleich große Unterordner werden nach Pfad sortiert, damit ihre Reihenfolge stabil bleibt.
- Ordnerbaum und Detailtabelle zeichnen nur die sichtbaren Zeilen.
- Beim erneuten Scan wird auch die Dateianzahl der bisherigen Ordner zurückgesetzt.
- Tests für Scan-Zählung, Sortierung und nicht lesbare Verzeichnisse wurden ergänzt. GUI-Tests verwenden plattformübergreifende Pfade.

## Gemeinsame Bibliotheken

DiskSize verwendet die Crates `rust-core-filesystem`, `rust-core-platform` und `rust-core-xlsx` aus [rust-core](https://github.com/wiederda/rust-core). Sie werden für Dateisystem- und Formatierungsfunktionen, Plattformfunktionen sowie Excel-Hilfsfunktionen eingesetzt. Die aufgelösten Versionen stehen in `Cargo.lock`.

## Prüfung

Im Projektverzeichnis können Sie die Prüfungen mit folgenden Befehlen ausführen.

```bash
cargo test --all-targets
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
```

Der Papierkorb-Test ist standardmäßig deaktiviert, da er einen echten Ordner verschiebt.

## GPUI

Die Oberfläche verwendet weiterhin egui/eframe. Ein Wechsel zu [GPUI](https://gpui.rs/docs/) würde die Umsetzung von Fenstern, Layout, Zeichnung und Eingabeverarbeitung erfordern. Scanner und Excel-Export sind von der Oberfläche getrennt.

Vor einer Umstellung sollten Startzeit, Scrollverhalten, Speicherverbrauch und Bedienbarkeit beider Oberflächen mit demselben großen Verzeichnis verglichen werden. Ein GPUI-Prototyp und Vergleichsmessungen liegen noch nicht vor.
