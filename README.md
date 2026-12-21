# DiskSize

DiskSize zeigt, welche Ordner und Dateien auf einem Laufwerk am meisten Platz belegen. Sie können durch die Ordner navigieren, Inhalte in den Papierkorb verschieben und die Ordnerübersicht als Excel-Datei speichern.

## Starten

1. Laden Sie das passende Paket von der [Releases-Seite](https://github.com/wiederda/DiskSize/releases) herunter und entpacken Sie es.
2. Starten Sie DiskSize. Unter Windows öffnen Sie dazu `DiskSize.exe`.
3. Klicken Sie auf das Laufwerk, das Sie untersuchen möchten.

Der Scan startet automatisch. Sie können das Fenster währenddessen weiter bedienen. Je nach Laufwerk und Anzahl der Dateien kann der Scan länger dauern.

## Ergebnisse ansehen

Links sehen Sie den Ordnerbaum. Klicken Sie auf einen Ordner, um seinen Inhalt rechts anzuzeigen. Mit dem Dreieck oder einem Doppelklick klappen Sie Unterordner auf und zu.

Rechts stehen Ordner und Dateien nach Größe sortiert. Die Spalte **Anteil** zeigt, wie viel Platz ein Eintrag innerhalb des ausgewählten Ordners belegt. Bei Ordnern umfasst die Größe auch deren Unterordner.

| Schaltfläche | Was passiert? |
| --- | --- |
| **← Zurück** | Kehrt zur Laufwerksauswahl zurück und bricht einen laufenden Scan ab. |
| **Erneut scannen** | Liest das Laufwerk noch einmal vollständig ein. |
| **Neu einlesen** | Aktualisiert die Dateiliste des ausgewählten Ordners. |
| **Im Explorer öffnen** | Öffnet den Ordner im Dateimanager Ihres Systems. |
| **Excel-Export** | Speichert die Ordnerübersicht als Excel-Datei. Verfügbar nach Abschluss des Scans. |

Oben sehen Sie unter anderem die gefundene Größe, die Anzahl der Dateien und Ordner sowie den Scanfortschritt. **Belegt** und **Frei** stammen vom Betriebssystem. Die gefundene Größe kann davon abweichen, etwa wegen nicht lesbarer Dateien oder reservierter Bereiche.

In der Laufwerksauswahl können Sie mit **Aktualisieren** neu angeschlossene Laufwerke anzeigen. Über das Sonnen- oder Mond-Symbol wechseln Sie zwischen hellem und dunklem Design.

## Dateien und Ordner in den Papierkorb verschieben

1. Wählen Sie den gewünschten Eintrag aus oder klicken Sie auf das Papierkorb-Symbol in seiner Zeile.
2. Prüfen Sie im Bestätigungsfenster den Pfad und die Größe.
3. Bestätigen Sie den Vorgang nur, wenn der richtige Eintrag ausgewählt ist.

Die Funktion steht nach dem Scan zur Verfügung. Das Stammverzeichnis des Laufwerks lässt sich nicht verschieben. Der freie Speicher steigt meist erst, wenn Sie den Papierkorb leeren.

**Wichtig unter Windows** Der Papierkorb muss für das Laufwerk aktiviert sein. Ist er in Windows deaktiviert, kann Windows Dateien endgültig löschen. Auf Laufwerken, die DiskSize als ungeeignet erkennt, ist die Funktion deaktiviert. Prüfen Sie Ihre Papierkorb-Einstellungen vor dem Verschieben.

Unter Linux benötigt das Verschieben `gio` aus GLib. Unter macOS wird dafür der Finder verwendet.

## Excel-Datei speichern

Klicken Sie nach Abschluss des Scans auf **Excel-Export**, wählen Sie einen Speicherort und speichern Sie die Datei. Die Tabelle enthält Ordnernamen, Pfade, Größen, Anteile und gegebenenfalls einen Hinweis auf fehlenden Zugriff.

Einzelne Dateien sind im Excel-Export nicht enthalten. Bei sehr großen Ergebnissen begrenzt Excel die Tabelle auf 1.048.576 Zeilen.

## Häufige Fragen

### Warum fehlen Ordner oder Größen?

DiskSize kann nur Ordner lesen, für die Sie Zugriff haben. Nicht lesbare Ordner werden als solche angezeigt und ihre Inhalte zählen nicht zur ermittelten Größe. Unter Windows kann ein Start über **Als Administrator ausführen** zusätzliche Ordner lesbar machen. Für normale Benutzerordner sind meist keine besonderen Rechte nötig.

### Kann ich nur einen einzelnen Ordner untersuchen?

In der grafischen Oberfläche wählen Sie ein ganzes Laufwerk. Für einzelne Ordner können Sie die Kommandozeilenversion verwenden.

### Was passiert mit Verknüpfungen?

Symbolischen Verknüpfungen folgt der Scan nicht. Dadurch werden verknüpfte Inhalte nicht erneut gezählt.

## Einzelne Ordner per Kommandozeile auswerten

Mit `disksize-cli` können Sie einen oder mehrere Ordner angeben. Jeder Ordner erhält ein eigenes Blatt in der Excel-Datei.

```powershell
disksize-cli "C:\Users" "D:\Projekte" -o Bericht.xlsx
```

Unter Linux und macOS verwenden Sie Ihre jeweiligen Pfade, zum Beispiel

```bash
disksize-cli "/home/name/Dokumente" -o Bericht.xlsx
```

| Option | Bedeutung |
| --- | --- |
| `-o DATEI` oder `--output DATEI` | Speicherort und Name der Excel-Datei |
| `-q` oder `--quiet` | Keine Statusmeldungen ausgeben |
| `-h` oder `--help` | Hilfe anzeigen |
| `-V` oder `--version` | Version anzeigen |

Ohne `-o` wird bei einem Ordner ein Name aus dem Ordnernamen gebildet. Bei mehreren Ordnern heißt die Datei `DiskSize_Export.xlsx`.
