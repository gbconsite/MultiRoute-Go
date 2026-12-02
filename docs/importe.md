---
title: Import von Shapes, KML oder CSV oder Excel nach MultiRoute Go!
description: Daten aus Fremdsystemen in MultiRoute Go! integrieren per Upload - KML oder Shape oder CSV
---

# 10. Importe
Dieses Kapitel beschreibt den Import von Gebietsgeometrien und GPX-Dateien. Informationen zur Erstbefüllung mit Adressdaten und zur Datenübernahme über
Schnittstellen finden Sie im Kapitel [Datenintegration](upload.md).

Bei entsprechenden Nutzerberechtigungen können Sie beispielsweise Ihre **KMLs** uploaden:


## Upload KML 

Unter ```Administration - Ausgaben``` wählen Sie "Anzeigen". Ganz unten auf der Seite haben Sie dann die Möglichkeit, den Upload von Geometrien durchzuführen.

![grafik](https://github.com/gbconsite/MultiRoute-Go/assets/99329016/cb291d4c-e27c-4982-8121-9c1f8d963fbf "Upload von Geometrien")

### KML-Datei vorbereiten

Damit die Gebietsflächen den richtigen Verteilbezirken zugeordnet
werden können, müssen die Felder in der KML-Datei wie folgt befüllt sein:

| KML-Feld | Inhalt |
|---|---|
| `Name` | Bezirksnummer |
| `Description` | Bezirksname |

**Beispiel:** Für den Verteilbezirk mit der Nummer „12345“ und dem
Namen „Innenstadt Nord“ tragen Sie in `Name` den Wert „12345“ und
in `Description` den Wert „Innenstadt Nord“ ein.

Eine korrekte Darstellung der Datei in einem Kartenprogramm allein
reicht nicht aus. Prüfen Sie vor dem Import auch die Feldbelegung.

Wenn Ihre Gebietsgrenzen in einem anderen Dateiformat vorliegen,
sprechen Sie uns bitte an.

Im nächsten Schritt gehen Sie nur noch in ```Administration - Verteilbezirke```, wählen ALLE aus und gehen ganz unten auf "Zuordnung erzeugen". 

Gebietsgeometrien und Gebäudezuordnungen sind getrennte Informationen:
Die Geometrie beschreibt die Gebietsgrenze, die Zuordnung legt fest, welche Gebäude zu einem Verteilbezirk gehören. Weitere Informationen
finden Sie unter [Gebietsplanung → Zuordnungen aktualisieren](gebietsplanung.md#zuordnungen-aktualisieren).


## GPX

Oder Sie möchten Ihre getrackten Routen/Touren, die als *.gpx vorliegen direkt [über die Gehfolge](gehfolgenoptimieren.md#tracks-touren-routen-abbilden) legen. Das erklären wir auch bei [Optimierungen in der Gehfolgenberechung](gehfolgenoptimieren.md).
