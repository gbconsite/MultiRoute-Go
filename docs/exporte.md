---
title: Exportmöglichkeiten für Auswertungen in Reports
description: Für Fans von Excel gibt es auch zahlreiche Auswertungsmöglichkeiten der täglich generierten Berechnungen. Per Export erhalten Sie Zusammenfassungen aller Gehfolgen eines Verteiltages oder einer Verteilschiene. Direkt passend für die Lohnabrechnung.
---

# 9. Exporte

Manuelle Exportmöglichkeiten bietet MultiRoute Go! an den verschiedensten Stellen. 

## Adressverwaltung 

Aus der Adressverwaltung heraus besteht die Möglichkeit Gebäude zu filtern und mit/ohne Zuordnungen zu exportieren.

![grafik](https://user-images.githubusercontent.com/99329016/167629229-2027f10c-694c-4c7e-9b66-4c94b316c7a9.png "Exportmöglichkeiten mit Hilfe von Filtern")

Auch die Zustellerhäuser (Abladestellen),  Start-/Endhäuser oder Depots können Sie hier exportieren. 

## Gehfolgen

In Ihrer aktuellen, aktiven Ausgabe können Sie auch jederzeit die Gehfolgen exportieren. Es wird immer die jeweils aktuellste Gehfolge für jedes Verkehrsmittel ausgegeben:
![grafik](https://user-images.githubusercontent.com/99329016/167630490-932c3daf-6822-4843-a81a-10da0d9c0640.png "Export der aktuellen Verteilschiene in MRGo")

Wie Sie Gehfolgen berechnen und die Ergebnisse aufrufen, erfahren Sie im Kapitel [Gehfolgenberechnung](gehfolgen.md).

### Gebäudeanzahl und Stoppdichte exportieren

Der Gehfolgenexport kann zusätzlich die Anzahl der Gebäude mit
Zustellung und die Stoppdichte in **Gebäuden je Kilometer** enthalten.

Die Gebäudeanzahl ist nicht mit der Anzahl der Abonnements
gleichzusetzen: Ein Gebäude mit mehreren Abonnements zählt
als ein Gebäudestopp.

Für die zusätzlichen Angaben im **CSV-Export** muss die entsprechende
Export-Erweiterung in den Kundeneinstellungen aktiviert sein.
Fehlen diese Spalten, wenden Sie sich an Ihren Administrator oder den Kundenservice.

Die Stoppdichte wird unabhängig von dieser Export-Einstellung
berechnet. Wie sie ermittelt wird, erläutert
[Gehfolgenberechnung → Dichteabhängige Geschwindigkeit](gehfolgen.md#dichteabhangige-geschwindigkeit).

## Arbeiten mit Gehfolgenexport
Sie erhalten zwei Dateien. 

![grafik](https://github.com/gbconsite/MultiRoute-Go/assets/99329016/7e10ce7d-0407-40b0-892e-f6966c1d6282 "zwei Export Dateien der Gangfolgenberechnung")

In "gehfolgen" erhalten Sie ALLE Informationen inklusive aller Steckpunkte zu ALLEN Gehfolgen der anzeigten Ausgabe.
In "gehfolgen-zusammenfassung" nur die Summierung der Zeiten/Strecken. 

Für Auswertungen des ZIP-Files in Excel gehen Sie am Besten folgendermaßen vor:

1. Entzippen der Datei.
2. Öffnen mit dem Editor, alles markieren [STRG+A], dann alles kopieren [STRG+C].
3. Öffnen Sie ein leeres Excel und nutzen Sie den Textkonvertierungsassistenten:
   
![grafik](https://github.com/gbconsite/MultiRoute-Go/assets/99329016/b6360eac-1c04-4fe0-8b77-82248113e2f6 "Excel Textkonvertierungs-Assistent")

Und navigieren Sie sich durch den Assistenten:

![grafik](https://github.com/gbconsite/MultiRoute-Go/assets/99329016/8aa885e8-7330-4946-9bd1-2d5e620627e3 "Excel Textkonvertierungs-Assistent")


![grafik](https://github.com/gbconsite/MultiRoute-Go/assets/99329016/294f66a2-9b96-47b9-9d8b-47cdf7c4a146 "Excel Textkonvertierungs-Assistent")

PIPE als Trennzeichen eingeben!

![grafik](https://github.com/gbconsite/MultiRoute-Go/assets/99329016/5071fdf3-52a5-491e-9646-2f8a44e5add7 "Pipe im Excel Textkonvertierungs-Assistent")

Öffnen Sie im Textkonvertierungs-Assistenten **„Erweitert“** und stellen
Sie folgende Trennzeichen ein:

- **Dezimaltrennzeichen:** Punkt (`.`)
- **Tausendertrennzeichen:** Komma (`,`)

So liest Excel die Nachkommastellen korrekt ein. Beispielsweise muss
der exportierte Wert `3.286` in einem deutsch eingestellten Excel als
`3,286` erscheinen – nicht als `3286`.

Falls bereits zu große Zahlen angezeigt werden, importieren Sie die
Datei mit diesen Einstellungen erneut. Ein nachträgliches Ändern der
angezeigten Nachkommastellen korrigiert falsch eingelesene Werte nicht.

4. Fertig stellen.
5. Nun können Sie alle Auswertungen in Excel mit korrekter Formatierung durchführen.



## Industriezeit
In vielen Exporten werden Zeiten als **Dezimalstunden (Industriestunden)**
ausgegeben. Die Nachkommastellen geben dabei den Anteil einer Stunde an.

| Dezimalstunden | Stunden und Minuten |
|---|---|
| 1,25 | 1 Stunde 15 Minuten |
| 1,50 | 1 Stunde 30 Minuten |
| 1,75 | 1 Stunde 45 Minuten |

**Wichtig:** 1,50 Stunden entsprechen nicht 1 Stunde 50 Minuten.

Um Dezimalstunden in Minuten umzurechnen, multiplizieren Sie den Wert
mit 60. Beispiel: **1,50 × 60 = 90 Minuten**.

## Eigenschaften der Verteilgebiete

Die gesetzten Parameter an den einzelnen Trägerbezirken können Sie sich auch exportieren. Beispielsweise aus einer Planungsausgabe mit Vorgaben für eine andere Ausgabe. Dazu einfach auf Administration - Verteilbezirke gehen.
Ganz unten über den *.CSV-Export erhalten Sie die Eigenschaften gebündelt zurück:

<img width="276" height="68" alt="grafik" src="https://github.com/user-attachments/assets/c3d576f0-8214-45a9-a4ec-bcb576f61f1b" />

Die exportierten Bezirkseigenschaften können Sie als Grundlage verwenden,
um Berechnungsparameter in eine andere Ausgabe zu übernehmen.
Prüfen Sie vor dem Import, ob die Bezirksnummern zu den Verteilbezirken
der Zielausgabe passen.

Die Anleitung finden Sie unter
[Gehfolgenberechnung → Parameter für die Gehfolgenberechnung](https://go.multiroute.de/handbuch/gehfolgen/#parameter-fur-die-gehfolgenberechnung).

## Gebietsgrenzen als KML oder KMZ exportieren

Sie können die Gebietsgrenzen Ihrer Verteilbezirke exportieren, um sie
in anderen Systemen oder bei Dienstleistern weiterzuverwenden.

Öffnen Sie `Administration → Verteilbezirke`. Am unteren Ende der Seite
finden Sie den Export als **KML** oder **KMZ**.

Viele Geoinformationssysteme können diese Dateien direkt einlesen.
Benötigt das Zielsystem stattdessen ein **Shapefile**, müssen Sie die
exportierte Datei anschließend mit einer geeigneten GIS-Anwendung
in dieses Format umwandeln.

<img width="325" height="76" alt="grafik" src="https://github.com/user-attachments/assets/6dd16263-a682-4ca1-9f12-ee6f40745d9c" />

## Straßenabschnitte exportieren

Mit dem Zusatzmodul **„Straßenabschnitte exportieren“** können Sie die
in MultiRoute Go! optimierten Bezirkszuordnungen als Straßenabschnitte
für die Übernahme in Ihr Verlagssystem ausgeben.

Die Hausnummernbereiche reichen jeweils bis zum letzten tatsächlich
vorhandenen Gebäude und werden nach geraden und ungeraden Hausnummern
unterschieden.

### Aufteilung bei unterschiedlichen Bezirkszuordnungen

Gehören Gebäude innerhalb einer Straße zu unterschiedlichen
Verteilbezirken, wird der Hausnummernbereich entsprechend aufgeteilt.
Dabei werden auch Hausnummernzusätze wie „a“ oder „b“ berücksichtigt.

**Beispiel:** Die ungeraden Hausnummern von 1 bis 3 gehören zu
Bezirk A. Nur Hausnummer 1b gehört zu Bezirk B. Der Export enthält
dann folgende Abschnitte:

| Verteilbezirk | Hausnummer von | Hausnummer bis |
|---|---|---|
| A | 1 | 1a |
| B | 1b | 1b |
| A | 1c | 3 |

Das Beispiel setzt voraus, dass die genannten Hausnummern vorhanden
sind. So bleibt erkennbar, welche Gebäude zu welchem Bezirk gehören.

### Straßenabschnittsexport aufrufen

1. Wählen Sie die gewünschte Ausgabe aus.
2. Öffnen Sie in der Adressverwaltung den Exportbereich.
3. Wechseln Sie unter **„Export Ausgabe: …“** zum Reiter
   **„Straßenabschnitte“**.
4. Wählen Sie die gewünschten Optionen und klicken Sie auf
   **„Datei-Export“**.

### Exportoptionen

| Option | Wirkung |
|---|---|
| **Nur Abschnitte mit Straßenabschnitts-ID** | Beschränkt den Export auf Abschnitte mit hinterlegter Straßenabschnitts-ID. |
| **Alle Adressen, ohne Bezirke** | Bildet Straßenabschnitte ohne Berücksichtigung der Bezirkszuordnungen. Verwenden Sie diese Option, wenn Sie ein Straßenverzeichnis ohne Aufteilung nach Verteilbezirken benötigen. |
| **CSV File ohne UTF-8 BOM** | Erstellt die CSV-Datei ohne zusätzliche UTF-8-Kennung. Aktivieren Sie diese Option, wenn Ihr Zielsystem eine Datei ohne BOM verlangt. |

Ohne die Option **„Alle Adressen, ohne Bezirke“** werden die Adressen
der aktuellen Ausgabe nach Straßenabschnitt und zugewiesenem
Verteilbezirk gruppiert.

Gerade und ungerade Hausnummern werden getrennt ausgegeben.
Die Spalte **„Parität“** kennzeichnet sie mit **G** für gerade
und **U** für ungerade oder **A** für alle.

**Hinweis:** Für diesen Export benötigen Sie das entsprechende Zusatzmodul.
Weitere Informationen finden Sie unter
[Zusatzmodule → Straßenabschnitte exportieren](https://go.multiroute.de/handbuch/zusatzmodule/#straenabschnitte-exportieren).
