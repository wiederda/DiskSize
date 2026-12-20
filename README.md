# DiskSize

**Finden Sie heraus, wo Ihr Speicherplatz geblieben ist.**

DiskSize ist ein schlankes Desktop-Programm, das ein Laufwerk einliest und alle
Ordner samt Unterordnern nach Größe sortiert anzeigt. So sehen Sie auf einen
Blick, welche Ordner den meisten Platz belegen – und können die Übersicht als
Excel-Datei exportieren. Für den ausgewählten Ordner listet DiskSize zusätzlich
die direkt darin liegenden Dateien auf, die größten zuerst.

- Läuft unter Windows, Linux und macOS
- Keine Installation, keine Cloud, keine Telemetrie
- Verschiebt Ordner und Dateien nur nach Rückfrage in den Papierkorb – ohne
  Papierkorb wird nichts gelöscht

## Entwicklung

DiskSize verwendet die lokalen Crates aus `rust-core`. Beide Repositories
müssen nebeneinander liegen:

```text
GitHub/
  DiskSize/
  rust-core/
```

Im Verzeichnis `DiskSize` lassen sich die Tests mit `cargo test --all-targets`
und die Anwendung mit `cargo run --bin DiskSize` starten. Die lokalen
Pfadabhängigkeiten übernehmen auch nicht eingecheckte Änderungen an rust-core.

### Bewertung von GPUI

Die Oberfläche verwendet derzeit egui/eframe. [GPUI](https://gpui.rs/docs/)
bietet GPU-beschleunigte Oberflächen und unterstützt die Desktop-Plattformen.
Für einen Wechsel müssten Fenster, Layout, Zeichnung, Eingaben, Dialoge und
Ereignisverarbeitung der Scan-Ansicht neu umgesetzt und geprüft werden.
Der Scanner und der Excel-Export sind bereits unabhängig von der Oberfläche.

Die aktuelle Optimierung begrenzt das Zeichnen der Tabellen auf sichtbare
Zeilen. Ein Wechsel zu GPUI ist noch nicht umgesetzt. Vor einer Entscheidung
sollten beide Oberflächen mit demselben großen Verzeichnis auf Startzeit,
Scrollen, Speicherverbrauch und Bedienbarkeit verglichen werden.

## Download und Schnellstart

Die aktuellen Builds stehen auf der
[Releases-Seite](https://github.com/wiederda/DiskSize/releases) bereit. Eine
Installation ist nicht nötig: Paket entpacken und `DiskSize.exe` starten.

1. **DiskSize starten.** Unter Windows genügt ein Doppelklick auf `DiskSize.exe`.
2. **Laufwerk auswählen.** Klicken Sie in der Liste auf das Laufwerk, das Sie
   untersuchen möchten. Der Scan startet sofort.
3. **Ergebnis ansehen.** Links sehen Sie den Ordnerbaum, rechts die Unterordner
   des ausgewählten Ordners mit Größe, Anteil und Größenbalken.
4. **Excel-Export (optional).** Sobald der Scan fertig ist, können Sie die
   komplette Ordnerübersicht als `.xlsx`-Datei speichern.

Der Scan läuft im Hintergrund, das Fenster bleibt währenddessen bedienbar. Je
nach Laufwerksgröße und Festplattengeschwindigkeit dauert er einige Sekunden
bis mehrere Minuten.

## Die Oberfläche

### Laufwerksauswahl

Beim Start zeigt DiskSize alle erkannten Laufwerke mit Gesamtgröße, belegtem und
freiem Speicher sowie einem Auslastungsbalken. Auch verbundene Netzlaufwerke mit
Laufwerksbuchstaben (z. B. `Z:\`) erscheinen in der Liste; nicht verbundene
Netzlaufwerke werden ausgeblendet.

- **Aktualisieren** liest die Laufwerksliste neu ein, z. B. nachdem ein
  USB-Stick angeschlossen wurde.
- Das Sonnen-/Mond-Symbol oben rechts wechselt zwischen hellem und dunklem
  Design. Die Auswahl wird gespeichert.

### Scan-Ansicht

Die Kopfzeile enthält den Pfad des untersuchten Laufwerks sowie diese
Schaltflächen:

| Schaltfläche | Funktion |
| --- | --- |
| **← Zurück** | Zurück zur Laufwerksauswahl. Ein laufender Scan wird abgebrochen. |
| **Erneut scannen** | Startet den Scan des Laufwerks neu. |
| **Excel-Export** | Speichert die Ordnerübersicht als `.xlsx`-Datei. Erst nach Abschluss des Scans verfügbar. |

Darunter fasst eine Leiste die wichtigsten Zahlen zusammen:

| Anzeige | Bedeutung |
| --- | --- |
| **Größe** | Gesamtgröße aller gefundenen Dateien im gescannten Laufwerk |
| **Belegt** | Vom Betriebssystem gemeldeter belegter Speicher |
| **Frei** | Vom Betriebssystem gemeldeter freier Speicher |
| **Dateien** | Anzahl der gefundenen Dateien |
| **Ordner** | Anzahl der gefundenen Ordner |
| **Zugriff verweigert** | Anzahl der Ordner, die nicht gelesen werden konnten |

Rechts daneben zeigt eine Fortschrittsanzeige den Stand des Scans an.

**Linke Seite – Ordnerbaum**

- Ein Klick auf einen Ordner wählt ihn aus und zeigt seinen Inhalt rechts an.
- Ein Klick auf das Dreieck (oder ein Doppelklick) klappt den Ordner auf bzw. zu.
- Die Zahl rechts neben dem Namen ist die Gesamtgröße inklusive aller
  Unterordner.

**Rechte Seite – Details**

Der Kopf zeigt Name, Pfad und Gesamtgröße des ausgewählten Ordners sowie seinen
Anteil am gesamten Laufwerk. **Im Explorer öffnen** zeigt den Ordner im
Dateimanager an (Windows: Explorer, macOS: Finder, Linux: Standard-Dateimanager).

**In den Papierkorb** verschiebt den ausgewählten Ordner in den Papierkorb des
Systems. Vorher fragt DiskSize nach und zeigt Pfad und Größe des Ordners an.
Die Schaltfläche ist erst nach Abschluss des Scans verfügbar; das
Stammverzeichnis des Laufwerks selbst kann nicht gelöscht werden. Einzelne
Ordner und Dateien lassen sich zusätzlich direkt in ihrer Tabellenzeile über
das Papierkorb-Symbol verschieben – ebenfalls erst nach einer Rückfrage.

Auf Laufwerken ohne Papierkorb (Netzlaufwerke, FAT/exFAT, RAM-Disks) ist die
Schaltfläche deaktiviert: Dort würde Windows sofort endgültig löschen – DiskSize
löscht dort deshalb gar nichts.

Die Tabelle darunter listet den Inhalt des ausgewählten Ordners auf –
Unterordner und die direkt darin liegenden Dateien, gemeinsam nach Größe
sortiert:

| Spalte | Bedeutung |
| --- | --- |
| **Name** | Name des Unterordners bzw. der Datei |
| **Größe** | Gesamtgröße inklusive aller Unterordner (bei Dateien: Dateigröße) |
| **Anteil** | Anteil am ausgewählten Ordner |
| **Elemente** | Anzahl der direkten Unterordner (bei Dateien „—“) |
| **Größenverteilung** | Balken zur schnellen visuellen Einordnung |
| **Aktion** | Papierkorb-Symbol zum Löschen der Zeile (nach Rückfrage) |

Ein Klick auf eine Ordnerzeile öffnet den Ordner und zeigt wiederum dessen
Inhalt. Über das Papierkorb-Symbol in der Aktionsspalte lassen sich einzelne
Ordner und Dateien nach einer Rückfrage in den Papierkorb verschieben. Die
Schaltfläche **Neu einlesen** liest die Dateiliste erneut ein, etwa nachdem
sich der Ordner außerhalb von DiskSize geändert hat.

## Excel-Export

Der Export ist verfügbar, sobald der Scan abgeschlossen ist. Beim Klick öffnet
sich ein Speichern-Dialog; als Dateiname wird `DiskSize_<Laufwerk>.xlsx`
vorgeschlagen.

Die Arbeitsmappe enthält das Blatt **Ordner** mit einer Kopfzeile (Quelle,
Gesamtgröße, Anzahl Ordner) und diesen Spalten:

- Ebene
- Name
- Pfad
- Größe (Bytes)
- Größe (lesbar formatiert)
- Anteil an der Gesamtgröße
- Status (z. B. „Zugriff verweigert“)

Der Export enthält **nur Ordner, keine einzelnen Dateien**. Bei extrem großen
Laufwerken wird der Export am Zeilenlimit von Excel (1.048.576 Zeilen)
abgeschnitten.

## Zugriffsrechte

Einige Ordner – etwa `System Volume Information` oder die Profile anderer
Benutzer – dürfen nur mit Administratorrechten gelesen werden.

- Nicht lesbare Ordner werden **rot und kursiv** dargestellt. In der
  Zusammenfassung und im Excel-Export erscheint der Hinweis
  „Zugriff verweigert“.
- Ihre Größe zählt nicht mit; die Zusammenfassung zeigt an, wie viele Ordner
  betroffen waren.
- Für ein möglichst vollständiges Ergebnis starten Sie DiskSize unter Windows
  über einen Rechtsklick auf die EXE und **Als Administrator ausführen**.

Für normale Benutzerordner sind keine besonderen Rechte nötig.

## Gut zu wissen

- **Es wird immer ein ganzes Laufwerk gescannt.** Ein einzelner Ordner kann
  derzeit nicht als Startpunkt gewählt werden.
- **Löschen geht nur in den Papierkorb.** DiskSize verschiebt Ordner und Dateien
  ausschließlich in den Papierkorb und nur nach einer Rückfrage. Der belegte
  Speicher wird erst frei, wenn der Papierkorb geleert wird – die Anzeige „Frei“
  bleibt deshalb direkt nach dem Verschieben unverändert. Auf Laufwerken ohne
  Papierkorb (Netzlaufwerke, FAT/exFAT) wird nichts gelöscht. Ist der Papierkorb
  in Windows abgeschaltet, löscht Windows beim Verschieben sofort endgültig.
- **Verknüpfungen werden nicht verfolgt.** Symlinks und Junctions werden
  übersprungen, damit keine doppelten Größen entstehen und keine Endlosschleifen
  auftreten.
- **Die Summen können leicht abweichen.** „Belegt“ und „Frei“ stammen vom
  Betriebssystem und enthalten auch Dateisystem-Overhead, reservierte Bereiche
  oder Dateien, auf die nicht zugegriffen werden kann.
- **Dateien direkt im Stammverzeichnis** sind in der Gesamtgröße enthalten und
  erscheinen in der Detailansicht des Stammverzeichnisses. Der Excel-Export
  enthält weiterhin nur Ordner.
- **Einstellungen** (helles/dunkles Design) werden unter
  `%APPDATA%\DiskSize\settings.txt` (Windows) bzw.
  `~/.config/DiskSize/settings.txt` (Linux/macOS) gespeichert.

## CLI-Version

Neben der grafischen Oberfläche gibt es `disksize-cli`. Sie scannt einen oder
mehrere Ordner und schreibt **pro Ordner ein eigenes Arbeitsblatt** in eine
Excel-Datei. Die CLI steht ebenfalls auf der
[Releases-Seite](https://github.com/wiederda/DiskSize/releases) zur Verfügung.

```powershell
disksize-cli "C:\Users" "D:\Projekte" -o Bericht.xlsx
```

Aufruf:

```
disksize-cli [OPTIONEN] <ORDNER>...
```

| Option | Bedeutung |
| --- | --- |
| `-o`, `--output <DATEI>` | Zieldatei. Ohne Angabe: `DiskSize_<Ordner>.xlsx` bei einem Ordner, sonst `DiskSize_Export.xlsx`. |
| `-q`, `--quiet` | Keine Statusmeldungen ausgeben. |
| `-h`, `--help` | Hilfe anzeigen. |
| `-V`, `--version` | Version anzeigen. |

Beispiele:

```powershell
# Ein Ordner
disksize-cli "C:\Users"

# Mehrere Ordner in eine Arbeitsmappe, ein Blatt pro Ordner
disksize-cli "C:\Users" "D:\Projekte" -o Bericht.xlsx
```

Die Blattnamen werden aus den Ordnernamen gebildet. Ungültige Excel-Zeichen
werden ersetzt, die Namen auf 31 Zeichen gekürzt und bei Doppelungen mit
`(2)`, `(3)` usw. ergänzt. Fortschritt und Zusammenfassung erscheinen auf
stderr; die Excel-Datei wird erst geschrieben, nachdem alle angegebenen Ordner
gescannt wurden..

