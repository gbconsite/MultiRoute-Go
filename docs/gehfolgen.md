---
title: Die optimale Gangfolge ist das Herzstück von MultiRoute Go! Reihenfolge zu Fuß oder mit einem Fahrzeug
description: Wie ist die optimale Laufreihenfolge für den Zusteller? MultiRoute Go! rechnet täglich neu und spart damit viele unnötige Meter und Zeit. Gangfolgen werden innerhalb weniger Sekunden gerechnet. Für ein ganzes Verbreitungsgebiet problemlos innerhalb von Minuten.
---

# **5. Gehfolgenberechnung**

Die Heuristik zur Gehfolgenoptimierung in MultiRoute Go! folgt dem Prinzip der lokalen Suche. Sie beginnt mit einer zufälligen Reihenfolge der zu beliefernden Gebäude (Abonnenten oder Vollverteilung) und versucht systematisch, durch eine einfache Vertauschoperation von zwei Gebäuden eine bessere Gehfolge zu erhalten. Lässt sich auf diese Weise keine bessere Gehfolge mehr finden, wird das Ergebnis zwischengespeichert und eine willkürliche Vertauschung in der Gehfolge sorgt für eine neue Ausgangsposition um weiterzusuchen. Damit die Heuristik nicht wieder in dieselbe "Sackgasse" gerät, werden diese Kombinationen gespeichert und im Optimierungsvorgang entsprechend berücksichtigt bzw. werden gemieden.

Zusätzlich zur grundsätzlichen Optimierung der Reihenfolge ist in MultiRoute Go! eine Heuristik in der Kostenberechnungsfunktion (eine "nahe Gebäude zuerst"-Logik) eingebaut. Wir sind in der Lage zu simulieren, dass der Zusteller am Anfang seiner Tour mehr Ballast mit sich trägt als am Ende. Daher wird am Anfang der Tour auf die zurückgelegten Strecken ein Multiplikator angesetzt, der die Strecke z.B. um 5% mehr kostet. Während der Optimierung wird somit darauf hingearbeitet, dass die kleineren Strecken dem Multiplikator ausgesetzt sind, anstelle von längeren. Der Optimierungs-Algorithmus läuft im Endeffekt in einer Schleife, die Anzahl Schleifendurchläufe entspricht proportional der Anzahl an Gebäuden in der Tour. Ergebnis ist dann eine Gehfolge, in der so früh wie möglich so viel Gewicht wie möglich verloren wird.

Nutzen Sie die verschiedenen Ergebnisse (z.B. Excel-Export) der Gehfolgenberechnung, um [Ausreißer eines Verteilbezirkes zu identifizieren](tipps.md#ausreier-identifizieren). Sie erkennen die Ausreißer, wenn bspw. ihre Durchschnittsdistanz zu anderen Gebäuden desselben Verteilbezirkes markant hoch ist. Identifzierte Gebäude können dann eventuell besser einem anderen Bezirk zugeordnet werden oder auf inaktiv gesetzt werden.

Der MultiRoute Go! Algorithmus erlaubt Berechnungen von mehreren hundert Adresspunkten je Gehfolge.

Aus dem Hauptmenü können Sie:

- Gehfolgenberechnungen starten
- bereits berechnete Gehfolgenverwaltung aufrufen
- Details zu Gehfolgen abrufen

![grafik](https://user-images.githubusercontent.com/99329016/168812352-792d9e58-1c1c-44af-92ad-7865627dd38d.png "Übersicht Gehfolgen")

## Abladestelle / Zustellerhaus

Für jede Gehfolgenberechnung sollte vorab eine [Abladestelle (Zustellerhaus)](spezialhaeuser.md#zustellerhaus-abladestelle-anlegenloschen) angegeben sein, damit der Startpunkt bekannt ist. Die Abladestelle kann sich innerhalb des Verteilbezirks befinden oder außerhalb. Grundsätzlich wird an der ersten Abladestelle **nicht** automatisch gesteckt. Soll auch an der Abladestelle im Bezirk gesteckt werden, geben Sie diese als [Starthaus](#start-endhaus) an.

## Start- /Endhaus

Manchmal ist es nötig, dass Sie in die Gehfolge eingreifen. Sie können ein Starthaus definieren, bei dem die _erste Steckung_ im Bezirk vorgenommen wird. Und genau so ein Endhaus, bei dem zuletzt gesteckt wird.
Bei "Rundweg im Verteilbezirk" können Sie auch vor der Berechnung "Starthaus automatisch optimieren" auswählen, um das bestmögliche Starthaus für die Route zu errechnen.
Wie Sie ein Gebäude als Start- oder Endhaus festlegen, erfahren Sie im Kapitel [Spezialhäuser](spezialhaeuser.md).

## Berechnen von Gehfolgen

Das Menü Gehfolgenberechnung wird über das Hauptmenü geöffnet. Das Symbol für die Gehfolgenberechnungen ist :fontawesome-solid-calculator:. Auch hier kann wieder mit einem zweiten Klick auf das Symbol das Menü ein-/ausgeklappt werden.

![grafik](https://user-images.githubusercontent.com/99329016/166660795-0f6367e1-7dbc-45e7-83b7-2cec9fe632b7.png "zwei Wege führen in die Gehfolgenberechnung")

Die Berechnung kann auch (aus der Gebietsplanung) über einen Klick auf den gewünschten Bezirk gestartet werden. Dort einfach auf den :fontawesome-solid-calculator: drücken.

![grafik](https://user-images.githubusercontent.com/99329016/166661323-4e0668fb-88f8-4ff3-a552-b2620e8d0a6d.png "Gehfolge berechnen mit Taschenrechner starten")

Im Menü Gehfolgenberechnung alternativ einfach die gewünschte Bezirksnummer eintippen:
![grafik](https://user-images.githubusercontent.com/99329016/166661505-c77fcf7a-0600-4955-83e7-b6008b812928.png "Bezirksnummer eingeben um Gehfolgenberechnung zu starten")

Und mit ```Berechnung starten``` den Berechnungsvorgang anstoßen.



## Einstellungen bei Gehfolgenberechnungen

Nicht jeder User sollte das Recht bekommen, in der Administration Einstellungen vornehmen zu können. Aber grundsätzlich können Sie die Angaben selbst administrieren. Wir geben Ihnen hier gerne weitere Erläuterungen, falls nötig.

Die Einstellung, ob es sich bei einer [Ausgabe](definitionen.md#ausgabe) um eine  **Aboverteilung** oder **Resthaushaltsverteilung** oder **Vollverteilung** handelt wird von uns für Sie eingestellt.

Für die Gehfolgenberechnung gelten die Einstellungen in folgender Rangfolge:

1. **Kunde:** Die allgemeinen Vorgaben gelten für alle zugehörigen Ausgaben und Verteilbezirke.
2. **Ausgabe:** Abweichende Einstellungen einer [Ausgabe](administration.md#ausgaben) haben Vorrang vor den Kundenvorgaben.
3. **Verteilbezirk:** Abweichende Einstellungen eines einzelnen Bezirks haben Vorrang vor den Vorgaben der Ausgabe und des Kunden.

Damit gilt für einen Parameter jeweils der Wert der spezifischsten Ebene, auf der eine abweichende Einstellung hinterlegt ist.

## Parameter für die Gehfolgenberechnung 

Um die hinterlegten Berechnungsparameter mehrerer Verteilbezirke zu prüfen und zu vergleichen, können Sie die [Eigenschaften der Verteilgebiete exportieren](exporte.md#eigenschaften-der-verteilgebiete).
Erstellen Sie den Export für die gewünschte Ausgabe. Die Tabelle zeigt die gespeicherten Werte der einzelnen Bezirke.

Wenn die Berechnungsparameter bereits als Excel- oder CSV-Datei vorliegen, können berechtigte Benutzer diese importieren:

1. Wählen Sie die gewünschte Ausgabe aus.
2. Öffnen Sie [Administration → Upload](administration.md#upload).
3. Wählen Sie die Upload-Option für Bezirkseigenschaften und anschließend die vorbereitete Datei aus.

<img width="1477" height="592" alt="grafik" src="https://github.com/user-attachments/assets/8b6da97a-3454-4c5c-aa83-6829e4a0abd0" />

## Routingprofile

Für die Gehfolgenberechnung stehen drei Routingprofile zur Verfügung:

- **Fuß** – für die Zustellung zu Fuß.
- **Fahrrad** – für die Zustellung mit dem Fahrrad.
- **Auto** – für die Zustellung mit dem Auto.

Das gewählte Profil bestimmt, welche Straßen und Wege für die
Routenberechnung berücksichtigt werden. Wählen Sie das Profil passend
zum eingesetzten Verkehrsmittel.

Informationen zur Berechnung längerer Verbindungen zwischen Zustellpunkten
finden Sie unter [Zwischenstrecken](#zwischenstrecken).

## Hauszugangsdistanz (HZD) Grenzwert

MultiRoute Go! nutzt für die Berechnungen der Gehfolgen die Kartengrundlagen von Open Street Map (OSM). In OSM sind alle notwendigen Informationen enthalten für die optimale Gehfolge. Zur Zustellung gehört auch der Weg von der Straße (Straßenankerpunkt in rosa) bis zum Gebäude (blau). Diese Informationen zur Distanz oder zum physikalischen Weg von der Straße bis zum Gebäude/Briefkasten sind nirgendwo hinterlegt.

MultiRoute Go! zeichnet eine direkte Linie zwischen dem Straßenankerpunkt und der Lage der Hauskoordinate (auch Gebäudestrecke oder Steckstrecke genannt). Im System selber kann vor der Berechnung ein Schwellenwert in Metern angegeben werden, ab welcher Entfernung der Wert in die Berechnung einbezogen wird. Ist zum Beispiel ein Wert von 10 Metern angegeben, so wird erst berechnet, wenn die Distanz größer 10 Meter ist. Diese 10 Meter werden dann von der Entfernung Straßenankerpunkt bis zur Hauskoordinate abgezogen.

In der Darstellung wird zwischen blauen und gelben Linien unterschieden. Eine blaue Linie bedeutet, dass die Hauszugangsdistanz unter dem Schwellenwert liegt. Es kommen in der Summierung der Strecke keine extra Meter dazu. Die gelbe Linie beschreibt Hauszugangsdistanzen über dem Schwellenwert.

![grafik](https://user-images.githubusercontent.com/99329016/168802809-ba4c96c0-451d-487b-9053-a69ff0789806.png "Beispiel HZD")

Diese über dem Schwellenwert befindlichen Meter können Sie in der Gehfolgenkonfiguration HIN und ZURÜCK zur Gesamtstrecke addieren. Die Summe wird separat ausgegeben. 

Für den Excel-Upload der Parameter, Wert in [m] angeben.

## Optimierungsmethode
Grundsätzlich kann als Optimierungsmethode für die Gehfolgenberechnung zwischen **drei verschiedene Arten** (mit Varianten) gewählt werden:

- **einfache Strecke**: Von der Abladestelle/Starthaus <span style="color: magenta;">&#x1f534;&#xfe0e;</span> die kürzest mögliche Strecke durch den Bezirk, kein fester Endpunkt:

![Einfache Strecke](https://github.com/gbconsite/MultiRoute-Go/assets/99329016/7f235bc3-e0dd-4b0f-8350-51a25bde64a3 "One Way open End"){ width="200" }

oder mit festem Endpunkt:

![Einfache Strecke mit festem Endhaus](https://github.com/gbconsite/MultiRoute-Go/assets/99329016/ac3f7227-6744-44d8-b036-752a1731df53 "fester Endpunkt"){ width="200" }


- **Rundweg**: Start und Ende an der Abladestelle <span style="color: magenta;">&#x1f534;&#xfe0e;</span> , auch wenn diese nicht im Bezirk selbst ist

![Rundweg](https://github.com/gbconsite/MultiRoute-Go/assets/99329016/0d83ffea-92e4-42a0-8086-7d94d4ab4e95 "Rundweg"){ width="200" }

- **Rundweg im Verteilbezirk**: Start an der Abladestelle <span style="color: magenta;">&#x1f534;&#xfe0e;</span> und zurück zur ersten Steckung (Starthaus) im Verteilbezirk

![Rundweg im Verteilbezirk](https://github.com/gbconsite/MultiRoute-Go/assets/99329016/14101711-3993-42ba-8826-7528adfc4220 "Rundweg nur im Verteilbezirk am ersten Punkt im Bezirk wieder ankommen"){ width="200" }




## Hauszugangs-Suchradius

Neben der [Hauszugangsdistanz](#hauszugangsdistanz-hzd-grenzwert) hilft Ihnen der **Hauszugangs-Suchradius**, den richtigen Zugang ([Ankerpunkt](#hauszugangsdistanz-hzd-grenzwert)) von einer Straße zum Haus zu finden. Es kann passieren, dass eine Straße mit einem anderen Straßennamen sich in der Nähe befindet. Falls es dort einen Gehweg gibt, kann dieser günstiger liegen.

Der **Hauszugangs-Suchradius** beeinflusst die Suche nach einem geeigneten Zugang zum Gebäude. Der [Hauszugangsdistanz-Grenzwert](#hauszugangsdistanz-hzd-grenzwert)
bestimmt dagegen, ab welcher Entfernung der Weg zwischen Straße und Gebäude in die Streckenberechnung einfließt.

Ein Beispiel:

Links: HZD Grenzwert 15 m, Suchradius 0 m              
Rechts: HZD Grenzwert 15 m, Suchradius 20 m
![grafik](https://user-images.githubusercontent.com/99329016/168803038-8df73c96-ce06-400f-b35f-a109390c5193.png "Anbindung für den Haussuchradius mit unterschiedlichen Grenzwerten")

In der Summe wird Ihnen das rechte Beispiel ein realistischeres Ergebnis geben.


## Geschwindigkeiten

Für unterschiedliche Streckenanteile können eigene Geschwindigkeiten
angesetzt werden:

- Hin- und Rückweg zum beziehungsweise vom Verteilbezirk
- Zustellstrecke im Verteilbezirk
- Hauszugangsdistanzen
- Zwischenstrecken

Für die Zustellstrecke kann die Geschwindigkeit anhand der
**Stoppdichte** und der Dichtematrix des verwendeten Transportmittels
ermittelt werden.

### Dichteabhängige Geschwindigkeit

Die Stoppdichte beschreibt die Anzahl der **Gebäudestopps je Kilometer**.
Sie berücksichtigt damit, wie dicht die Zustellstopps entlang der
Strecke aufeinanderfolgen.

Bei wenigen Stopps je Kilometer sind längere zusammenhängende Fahrten
möglich. Bei vielen Stopps fällt die durchschnittliche Geschwindigkeit
üblicherweise geringer aus.

In der Dichtematrix ist für jeden Dichtebereich eine Geschwindigkeit
hinterlegt. MultiRoute Go! ermittelt bei der Gehfolgenberechnung die
Stoppdichte und verwendet für die Zustellstrecke die Geschwindigkeit
der passenden Dichteklasse.

#### Beispiel: Fahrrad

Die folgende Dichtematrix zeigt beispielhafte Einstellungen für
das Transportmittel „Fahrrad“:

| Dichteklasse | Untere Grenze (Gebäudestopps/km) | Obere Grenze (Gebäudestopps/km) | Geschwindigkeit |
|---|---:|---:|---:|
| 1 | 0 | 5 | 10 km/h |
| 2 | 5 | 10 | 7,9 km/h |
| 3 | 10 | 15 | 7,5 km/h |
| 4 | 15 | 20 | 7 km/h |
| 5 | 20 | 25 | 6,2 km/h |
| 6 | 25 | 30 | 5,5 km/h |
| 7 | 30 | unbegrenzt | 4,5 km/h |

Ergibt die Berechnung beispielsweise **12 Gebäudestopps je Kilometer**,
wird die Geschwindigkeit der **Dichteklasse 3** angesetzt:
Die Zustellstrecke wird mit **7,5 km/h** berechnet.

Die Werte sind ein Konfigurationsbeispiel. Für jedes Transportmittel
können eigene Dichteklassen und Geschwindigkeiten hinterlegt werden.
Die genannten Werte sind ein Konfigurationsbeispiel und keine
allgemeingültigen Vorgaben.

Die zugrunde liegenden Geschwindigkeitswerte basieren auf der
Geschwindigkeitstabelle von **Markus Bohl**. Weitere Hintergründe
erläutert der
[Blogbeitrag zur automatischen Stoppdichte und Geschwindigkeitsplanung](https://go.multiroute.de/handbuch/blog/2026/05/22/routenoptimierung-mit-multiroute-go-automatische-stoppdichte--intelligente-geschwindigkeitsplanung/).

### Zwischenstrecken und Stoppdichte

Längere Verbindungen ohne Zustellung werden bei der Dichteberechnung
gesondert behandelt:

- Die Längen der Zwischenstrecken werden von der Strecke im
  Verteilbezirk abgezogen.
- Je Zwischenstrecke wird ein Gebäude aus der für die Dichte
  verwendeten Gebäudeanzahl herausgerechnet.

Die Dichteklasse wird anhand der verbleibenden Zustellstrecke und
Gebäudeanzahl ermittelt. Das Herausrechnen eines Gebäudes betrifft
ausschließlich die Dichtebilanz; das Gebäude wird weiterhin zugestellt.

Die Zustellstrecke erhält die Geschwindigkeit aus der Dichtematrix.
Zwischenstrecken werden mit ihrer gesonderten Geschwindigkeit
berechnet und bleiben vollständig in der Strecken- und
Zeitberechnung enthalten.

Die Formel und ein Rechenbeispiel finden Sie unter
[Zwischenstrecken](#zwischenstrecken).

### Änderungen an Route oder Transportmittel

Die Stoppdichte wird bei jeder Gehfolgenberechnung neu ermittelt.
Wenn Sie das Transportmittel wechseln, kann sich durch das zugehörige
Routingprofil auch der Routenverlauf ändern. Dadurch können andere
Streckenlängen und eine andere Stoppdichte entstehen.

Verwendet wird die Dichtematrix des für die Berechnung eingesetzten
Transportmittels.

Wie Sie Transportmittel, Standardgeschwindigkeiten, Stoppzeiten und
Dichteklassen hinterlegen, erfahren Sie unter
[Administration → Transportmittel](https://go.multiroute.de/handbuch/administration/#transportmittel).

## Rüstzeit

Die Rüstzeit berücksichtigt die Vorbereitung der Zustellung,
beispielsweise das Sortieren und Bereitstellen der Sendungen.

Sie wird zusätzlich zu den Wege-, Stopp- und Steckzeiten berücksichtigt.

### Feste und mengenabhängige Rüstzeit

Die Rüstzeit kann sich aus zwei Bestandteilen zusammensetzen:

- **Feste Rüstzeit:** Ein festgelegter Zeitbetrag je Gehfolge,
  angegeben in Minuten.
- **Mengenabhängige Rüstzeit:** Ein zusätzlicher Zeitbetrag je
  Exemplar, angegeben in Sekunden.

Die mengenabhängige Rüstzeit wird zur festen Rüstzeit addiert.
Welche Mengen zugrunde liegen, hängt von der Verteilart und
der eingerichteten Datenübernahme ab.

### Rüstzeit in den Ergebnissen

Die reine **„Dauer Strecke“** enthält keine Rüstzeit.
In den entsprechend bezeichneten Gesamtzeiten mit Steck- und
Rüstzeit wird sie berücksichtigt.

## Steckzeiten

Wir unterscheiden standarmäßig zwischen der 1. Steckung an einem Gebäude und der 2. Steckung an einem Gebäude. 
Möchten Sie je Produkt (Zeitung, Zeitschrift, Brief) unterschiedliche Steckzeiten hinterlegen, können wir dies im Rahmen der automatisierten Datenübernahme berücksichtigen.

## Stoppzeit je Gebäude

Die Stoppzeit berücksichtigt den zusätzlichen Zeitaufwand für einen
Zustellstopp an einem Gebäude, beispielsweise für das Abstellen des
Fahrrads oder das Aussteigen aus dem Fahrzeug.

Sie wird **einmal je Gebäude mit Zustellung** angesetzt – unabhängig
davon, wie viele Sendungen dort zugestellt werden. Die Stoppzeit
kommt zu den Steckzeiten hinzu.

**Beispiel:** An einem Gebäude werden drei Zeitungen zugestellt.
Die Stoppzeit fällt einmal an. Zusätzlich werden die hinterlegten
Steckzeiten für die erste und die weiteren Zustellungen berücksichtigt.

Die Stoppzeit wird in **Sekunden** angegeben. Sie können sie beim
Transportmittel oder direkt beim Verteilbezirk hinterlegen.

Weitere Angaben zu den Transportmitteln finden Sie unter
[Administration → Transportmittel](administration.md#transportmittel).

## Zwischenstrecken

Zwischenstrecken sind längere Verbindungen zwischen Zustellpunkten, für die eine eigene Geschwindigkeit angesetzt wird. Über den **Zwischenstreckengrenzwert** legen Sie fest, ab welcher Entfernung ein Abschnitt als Zwischenstrecke behandelt wird.

Das ist beispielsweise sinnvoll, wenn innerhalb eines Gebiets zu Fuß zugestellt und eine längere Verbindung mit einem Fahrzeug zurückgelegt wird. Auch bei einer reinen Autozustellung unterscheiden sich die Geschwindigkeiten: In Bereichen mit vielen Zustellstopps ist die Durchschnittsgeschwindigkeit niedriger als auf längeren Verbindungen ohne Zustellung.

### Grenzwert und Geschwindigkeit

Für Zwischenstrecken hinterlegen Sie einen Grenzwert und eine gesonderte Geschwindigkeit. Bleibt das Geschwindigkeitsfeld leer und ist nur ein Grenzwert angegeben, verwendet MultiRoute Go! die hinterlegte [Geschwindigkeit für den Hin- und Rückweg](#geschwindigkeiten).

Die Einstellungen können je Verteilbezirk angepasst werden. Beachten Sie dabei die [Rangfolge der Einstellungen](#einstellungen-bei-gehfolgenberechnungen).

### Berücksichtigung bei der Dichteberechnung

Bei der dichteabhängigen Geschwindigkeitsberechnung werden Zwischenstrecken und die verbleibende Zustellstrecke getrennt betrachtet. So senken lange Verbindungen ohne Zustellung nicht die berechnete Stoppdichte der eigentlichen Zustellstrecke.

Für die Dichteberechnung werden:

- die Längen aller Zwischenstrecken von der Strecke im Verteilbezirk abgezogen;
- je Zwischenstrecke ein Gebäude – das Start- oder Zielgebäude dieser Verbindung – aus der für die Dichte verwendeten Gebäudeanzahl herausgerechnet.

Die Stoppdichte ergibt sich damit aus:

**Stoppdichte = (Gebäudeanzahl − Anzahl der Zwischenstrecken) /
(Strecke im Verteilbezirk in km − Summe der Zwischenstrecken in km)**

**Wichtig:** Das Herausrechnen eines Gebäudes dient ausschließlich der Dichteberechnung. Das Gebäude bleibt Teil der Gehfolge und wird weiterhin zugestellt.


### Rechenbeispiel

Eine Gehfolge umfasst **8 Gebäude** und **5 km Strecke im Verteilbezirk**.
Darin ist eine **3 km lange Zwischenstrecke** enthalten.

| Größe | Berechnung | Ergebnis |
|---|---|---|
| Zustellstrecke für die Dichteberechnung | 5 km − 3 km | 2 km |
| Gebäudeanzahl für die Dichteberechnung | 8 − 1 | 7 |
| Stoppdichte | 7 Gebäude ÷ 2 km | 3,5 Stopps/km |

<img width="6144" height="3456" alt="Rechenbeispiel Dichteberechnung" src="https://github.com/user-attachments/assets/91023df4-6287-4a3e-b929-d0eba7ac403f" />

Die beiden Streckenanteile erhalten jeweils ihre passende Geschwindigkeit:

- **Zustellstrecke:** Für die verbleibenden 2 km wird die Geschwindigkeit der ermittelten Dichteklasse angesetzt.
- **Zwischenstrecke:** Für die 3 km lange Verbindung wird die hinterlegte Zwischenstreckengeschwindigkeit verwendet.

Die Wegezeiten beider Anteile werden anschließend addiert. Die Zwischenstrecke bleibt somit vollständig in der Strecken- und Zeitberechnung enthalten, beeinflusst aber nicht die Dichteklasse der verbleibenden Zustellstrecke.

## Gehfolgenberechnung manuell anstoßen

Beim manuellen Anstoßen gibt es noch die folgenden Möglichkeiten, für diesen einen gewählten Bezirk oder sogar für alle Bezirke der aktuellen Ausgabe, die die globalen Kundeneinstellungen übersteuern:

![grafik](https://user-images.githubusercontent.com/99329016/168778910-a3738773-2c01-4228-9d8b-540d2c9b482d.png "Gehfolgen manuell berechnen")

Sie können auch direkt ALLE Gehfolgen der jeweiligen Verteilschiene (Ausgabe) anstoßen. Nach wenigen Sekunden sind alle aktuellen Berechnungen durch:

![grafik](https://github.com/user-attachments/assets/13efc0e1-4289-414e-9e24-e9c977d480da "alle Gehfolgen auf einmal berechnen")


## Aufruf von berechneten Gehfolgen

Der Aufruf der berechneten Gehfolgen :material-folder-open-outline: können Sie mit Hilfe des "Filters" gezielt nach Gehfolgen eines Verteilbezirks filtern oder nach einer bestimmten Gehfolgennummer. 
Über den :material-arrow-up:{style="color:#0078A8"} können Sie die Spalten selbst festlegen, die angezeigt werden sollen.

![grafik](https://user-images.githubusercontent.com/99329016/170687969-7475d998-8da4-4cf0-b0af-cb08a5af17be.png "Spalten definieren beim Aufruf von berechneten Gehfolgen")

Bei den Aktionen stehen in der Kurzübersicht die Ergebnisse der Gehfolgen zur Verfügung und sie können gelöscht (Mülleimer) werden.

Wenn Sie berechnete Gehfolgen exportieren möchten, finden Sie die verfügbaren Möglichkeiten unter [Exporte → Gehfolgen](exporte.md#gehfolgen).


## Das Höhenprofil

Mit jeder Gehfolgenberechnung wird automatisch ein Höhenprofil erzeugt.

Dieses Höhenprofil ermöglicht es Ihnen, die sog. [Reliefenergie](https://de.wikipedia.org/wiki/Reliefenergie) des jeweiligen Verteilbezirkes einzuschätzen.

Das Höhenprofil wird als interaktive Grafik auf der Karte oben rechts ausgegeben. Dort haben Sie die Möglichkeit, die Gehfolge mit der Maus virtuell abzufahren und für jeden Wegpunkt der Gehfolge die Höhe abzufragen. Zusätzlich finden Sie die Informationen zu höchstem und niedrigstem Punkt der Gehfolge sowie Aufstieg gesamt auch in den Detailinformationen zur Gehfolge auf der linken Seitenleiste:

![grafik](https://user-images.githubusercontent.com/99329016/170688820-3f3079d4-b464-48cb-b0e6-4bc2e275092c.png "Detailinformationen zum Höhenprofil eines Zeitungsbezirks")

Diese Informationen zur Geländehöhe sind ebenfalls im Excel-Export und im GPX-Export enthalten.

Bis März 2026 haben wir das Höhenprofil aus der [Shuttle Radar Topography Mission (SRTM)](https://de.wikipedia.org/wiki/SRTM-Daten), einer NASA Mission im Jahr 2000 verwendet.Seit März 2026 wurde umgestellt auf ein [aktuelleres Geländemodell](blog/posts/MRGo_260317.md), das mit Ensemble Machine Learning (EML) aus drei aktuellen digitalen Oberflächemodellen errechnet wurde. Die gewonnenen Erkenntnisse zum Höhenprofil werden bei jeder Gehfolgenberechnung automatisch mit der Route der Gehfolge verknüpft.


## Fehler bei der Gehfolgenberechnung

**Die häufigsten Fehler:**

- Es sind **keine Abos** vorhanden, Sie haben aber die **Aboberechnung** aktiviert.
- Ihr Verteilbezirk enthält nur **eine** Adresse, sodass keine Route berechnet werden kann.

## Routing Debuginfo

Noch häufiger hängen die Probleme nicht mit MultiRoute Go! selbst zusammen, sondern mit den zugrunde liegenden OSM-Daten (OpenStreetMap). Beispiele:

- **Falsch gesetzte Sperren** – es wird eine Straße blockiert, die eigentlich befahrbar oder begehbar ist.  
- **Fehlerhafte Einbahnstraßen-Attribute** – eine Straße ist nur in eine Richtung freigegeben, obwohl das in der Realität nicht stimmt oder vielleicht ist auch nur die falsche Richtung angegeben.
- **Fehlende Anbindungen ans Straßennetz** – einzelne Straßenabschnitte sind nicht mit dem restlichen Netzwerk verbunden. Dadurch entstehen kleine „Inseln“, die von außen nicht erreichbar sind.  

Um diese Fehler zu erkennen können (berechtige User) rechts im Menü die zum Verkehrsmittel verwendeten Routing-Infos abrufen:

<img width="319" height="665" alt="grafik" src="https://github.com/user-attachments/assets/e498b1a9-0f1c-4ff7-b051-810e4acc1e82" />



Diese zusätzlichen Ebenen geben einen Hinweis, wo es aufgrund fehlerhafter OSM-Daten zu Routingproblemen kommt.
### Farblegenden der Routing-Debuginfo

Die Farben zeigen die Geschwindigkeiten im jeweiligen Routingprofil.
Routinginseln werden unabhängig von ihrer Geschwindigkeit in
**Magenta (Pink)** dargestellt.

#### Zu Fuß

| Farbe | Bedeutung |
|-------|-----------|
| **<span style="color:#FF37EF">MAGENTA (PINK)</span>** | Routinginsel – unabhängig von der Geschwindigkeit |
| **<span style="color:#ff0000">ROT</span>** | 0 km/h |
| **<span style="color:#dcffdc">BLASSES GRÜN</span>** | Über 0 bis einschließlich 2 km/h |
| **<span style="color:#90ee90">HELLGRÜN</span>** | Über 2 bis einschließlich 4 km/h |
| **<span style="color:#3cb371">GRÜN</span>** | Über 4 bis einschließlich 6 km/h |
| **<span style="color:#006400">DUNKELGRÜN</span>** | Über 6 km/h |

#### Fahrrad

| Farbe | Bedeutung |
|-------|-----------|
| **<span style="color:#FF37EF">MAGENTA (PINK)</span>** | Routinginsel – unabhängig von der Geschwindigkeit |
| **<span style="color:#ff0000">ROT</span>** | 0 km/h |
| **<span style="color:#66c2a5">TÜRKISGRÜN</span>** | Über 0 bis einschließlich 10 km/h |
| **<span style="color:#47dda4">MINTGRÜN</span>** | Über 10 bis einschließlich 20 km/h |
| **<span style="color:#f46d43">ORANGEROT</span>** | Über 20 bis einschließlich 40 km/h |
| **<span style="color:#9e0142">DUNKELMAGENTA</span>** | Über 40 km/h |

#### Kfz

| Farbe | Bedeutung |
|-------|-----------|
| **<span style="color:#FF37EF">MAGENTA (PINK)</span>** | Routinginsel – unabhängig von der Geschwindigkeit |
| **<span style="color:#ff0000">ROT</span>** | 0 km/h |
| **<span style="color:#66c2a5">HELLGRÜN</span>** | Über 0 bis einschließlich 25 km/h |
| **<span style="color:#47dda4">GRÜN</span>** | Über 25 bis einschließlich 50 km/h |
| **<span style="color:#f46d43">ORANGE</span>** | Über 50 bis einschließlich 100 km/h |
| **<span style="color:#9e0142">DUNKELROT</span>** | Über 100 km/h |

