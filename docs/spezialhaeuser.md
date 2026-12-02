---
title: Gebäude mit besonderen Aufgaben sind Spezialhäuser, dazu gehören Abladestellen/Zustellerhäuser und definierte Start- und Endhäuser
description: Abladestellen im oder außerhalb des Bezirks anlegen und ändern, Route beeinflussen durch Starthäuser und Endhäuser; Depots für Nachladevorgänge anlegen bei schweren Gewichten und in die Gehfolge mit einfließen lassen
---

# **4. Spezialhäuser**

Spezialhäuser übernehmen besondere Aufgaben bei der Gehfolgenberechnung:

| Spezialhaus | Funktion |
|---|---|
| **Zustellerhaus / Abladestelle** | Ausgangspunkt der Tour, beispielsweise der Ort, an dem der Zusteller die Zeitungen übernimmt. Kann innerhalb oder außerhalb des Verteilbezirks liegen. |
| **Starthaus** | Gebäude, an dem die erste Zustellung im Verteilbezirk erfolgt. |
| **Endhaus** | Gebäude, an dem die letzte Zustellung im Verteilbezirk erfolgt. |
| **Depot** | Zusätzliche Abladestelle zum Nachladen während der Tour. Erfordert das Zusatzmodul „Nachladen“. |

Die Abladestelle und das Starthaus können unterschiedliche Orte sein:
Der Weg von der Abladestelle zur ersten Zustellung gehört zum Hinweg.

Die Farben der Gebäudepunkte erläutert
[Gebietsplanung → Bedeutung der Punkteinfärbungen](https://go.multiroute.de/handbuch/gebietsplanung/#bedeutung-der-punkteinfarbungen).

## Zustellerhaus / Abladestelle anlegen/löschen
Das **Zustellerhaus** kann sich innerhalb oder außerhalb eines Trägerbezirks befinden. Das **Starthaus** muss sich hingegen im Bezirk befinden. Hier helfen die verschiedenen Symbole in MultiRoute Go!. 

Bsp.

Wir legen ein **Zustellerhaus** <span style="color: magenta;">&#x1f534;&#xfe0e;</span> außerhalb des Bezirks an und fügen ein **Starthaus** <span style="color: yellow;">&#x1f534;&#xfe0e;</span>ein:
Der Bezirk, zu dem Sie Änderungen eingeben, muss **aktiv** sein. Siehe auch [Bezirke bearbeiten](gebietsplanung.md#gebiete-bearbeiten)

Wenn Sie schon genau wissen, wo sich das Zustellerhaus befindet, können Sie auf der Karte dorthin navigieren. Alternativ geben Sie die entsprechende Adresse in der Adressverwaltung ein und drücken auf die OI:
![grafik](https://user-images.githubusercontent.com/99329016/161263040-7bf1e58a-d4f8-442d-b324-66ff0a066a6e.png "Abladestellen mit Hilfe der eindeutigen Objekt-ID suchen")

Nun können Sie im Menü des Gebäudes die **Abladestelle** definieren in dem Sie auf das :fontawesome-solid-user:{style="color:blue"} klicken.

![grafik](https://user-images.githubusercontent.com/99329016/161263193-baf56f65-057e-484c-a5f8-2bf304947920.png "Abladestellen festlegen")

Die Abladestelle wird nun als <span style="color: magenta;">&#x1f534;&#xfe0e;</span> Punkt dargestellt. 

Beim Klick auf einen Bezirk kann ich nun immer kontrollieren, ob es ein **Zustellerhaus** gibt oder nicht:
![grafik](https://user-images.githubusercontent.com/99329016/161264032-8f6cc353-354e-4e92-999e-c2fa5124de0b.png "Ablagestelle abfragen")

Durck Klick auf das weiße Männchen auf blauem Hintergrund hüpfe ich direkt zu meiner **Abladestelle**. Ein *erneuter Klick* auf das Symbol **löscht** die Abladestelle.

❗ Beim Zustellerhaus wird nicht gesteckt! Soll dies geschehen, bitte **nur** als Starthaus festlegen.

### Zugehörige Verteilbezirke einer Abladestelle anzeigen

Klicken Sie in der Karte auf eine Abladestelle beziehungsweise
ein Zustellerhaus. Die zugehörigen Verteilbezirke werden farblich
hervorgehoben.

So erkennen Sie, welche Verteilbezirke von derselben Abladestelle
aus versorgt werden.

## Start-/Endhaus festlegen

Mit dem Starthaus bestimmen Sie, an welchem Gebäude die erste Zustellung
erfolgt. Das Endhaus legt das Gebäude für die letzte Zustellung fest.
Beide Gebäude müssen sich innerhalb des Verteilbezirks befinden.

1. Aktivieren Sie den gewünschten Verteilbezirk.
2. Klicken Sie auf das Gebäude, das Sie festlegen möchten.
3. Wählen Sie im Gebäudemenü das passende Symbol:
   - **Grünes Häuschen:** Gebäude als Starthaus festlegen.
   - **Rotes Zielfähnchen:** Gebäude als Endhaus festlegen.

Wie Start- und Endpunkt mit der gewählten Routenform zusammenhängen,
erläutert der Abschnitt
[Gehfolgenberechnung → Optimierungsmethode](https://go.multiroute.de/handbuch/gehfolgen/#optimierungsmethode).

### Starthaus automatisch bestimmen

Bei der Berechnungsart **„Rundweg im Verteilbezirk“** können Sie
**„Starthaus automatisch optimieren“** auswählen.

MultiRoute Go! ermittelt dann das Gebäude im Verteilbezirk mit
der kürzesten Strecke zum hinterlegten Zustellerhaus beziehungsweise
zur Abladestelle. Dieses Gebäude wird als Starthaus verwendet.

**Wichtig:** Die Funktion sucht keine neue oder bessere Abladestelle.
Die hinterlegte Abladestelle bleibt unverändert. Automatisch bestimmt
wird nur das Gebäude, an dem die Zustellung im Verteilbezirk beginnt.

## Depot anlegen
Wenn Sie auch über das [Zusatzmodul "Nachladen"](zusatzmodule.md#nachladen-an-depots) verfügen, können Sie zusätzlich zum Zustellerhaus (Abladestelle) auch weitere Abladestellen, dann **Depots** genannt, anlegen. Ist das Zusatzmodul bei Ihnen aktiviert, gehen Sie wie oben beschrieben vor, setzen aber nicht das :fontawesome-solid-user:{style="color:blue"} Symbol, sondern :fontawesome-solid-box-archive:{style="color:blue"}

![grafik](https://user-images.githubusercontent.com/99329016/168281433-8978a6a8-9cac-43a1-b15a-e06bf8b5e77c.png "Depot setzen als zusätzliche Abladestelle")

**Wichtig:** Damit die Depots bei der Routenberechnung berücksichtigt werden,
müssen Sie das Nachladen auch beim Starten der Gehfolgenberechnung aktivieren.

Die Einstellungen zu Zuladung, Gewicht und Stückzahl erläutert der Abschnitt
[Zusatzmodule → Nachladen an Depots](https://go.multiroute.de/handbuch/zusatzmodule/#nachladen-an-depots).
