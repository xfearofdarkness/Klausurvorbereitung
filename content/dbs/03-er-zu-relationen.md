---
id: er-zu-relationen
title: ER-Modelle in Relationen überführen
icon: 🔗
---

## Karte: Entity-Mengen abbilden
quelle: Kap3-ERM2RM.pdf, Folie 4

Für jede Entity-Menge entsteht eine eigene Relation. Einfache Attribute werden Spalten, zusammengesetzte Attribute werden in Teilattribute zerlegt und die Schlüsselattribute bilden den Primärschlüssel.

## Karte: n:m-Beziehungen abbilden
quelle: Kap3-ERM2RM.pdf, Folien 5-7

Eine n:m-Beziehung erhält eine eigene Relation mit Fremdschlüsseln zu den beteiligten Entity-Mengen und den Attributen der Beziehung. Im Beispiel Projektmitarbeit bilden Personen- und Projektnummer gemeinsam den Primärschlüssel, und die Stunden sind ein Beziehungsattribut.

## Karte: n:1- und 1:1-Beziehungen abbilden
quelle: Kap3-ERM2RM.pdf, Folien 8-9

Bei n:1 kann der Primärschlüssel der 1-Seite als Fremdschlüssel in die Tabelle der n-Seite aufgenommen werden. Bei 1:1 kommen beide Seiten als referenzierende Seite infrage. Die Folien wählen im Dekanatsbeispiel die Variante, die NULL-Werte vermeidet.

## Karte: Mehrstellige Beziehungen und mehrwertige Attribute
quelle: Kap3-ERM2RM.pdf, Folien 10-11

Das Beispiel Lieferung führt die Schlüssel von Lieferant, Projekt und Teil als Fremdschlüssel in einer eigenen Relation zusammen. Mehrere Lieblingsessen einer Person modelliert die Folie in einer eigenen Relation mit Personennummer als Fremdschlüssel und einem Attribut für das Essen.

## Karte: Generalisierung im relationalen Modell
quelle: Kap3-ERM2RM.pdf, Folien 12-15

Bei vertikaler Partitionierung ist eine Instanz auf die Tabellen ihrer Klassen verteilt, die ID wird wiederholt. Bei horizontaler Partitionierung steht sie vollständig in ihrer Hausklasse. Bei voller Redundanz steht sie mit den jeweiligen Attributen in jeder Klasse, zu der sie gehört.

## Ablauf: Projektmitarbeit als eigene Tabelle abbilden
nach: n:m-Beziehungen abbilden
quelle: Kap3-ERM2RM.pdf, Folien 4-5

```json
{
  "id": "mitarbeit-abbilden",
  "visual": {
    "kind": "graph",
    "directed": true,
    "nodes": [
      { "id": "p", "label": "P", "x": 14, "y": 36, "note": "PERSON" },
      { "id": "m", "label": "M", "x": 50, "y": 9, "note": "MITARBEIT" },
      { "id": "j", "label": "J", "x": 86, "y": 36, "note": "PROJEKT" }
    ],
    "edges": [
      { "to": "p", "label": "PersNr", "from": "m" },
      { "to": "j", "label": "ProjNr", "from": "m" }
    ]
  },
  "steps": [
    {
      "title": "Entity-Mengen übernehmen",
      "text": "PERSON und PROJEKT werden eigene Tabellen mit PersNr bzw. ProjNr als Primärschlüssel.",
      "highlights": [
        { "kind": "graph-node", "node": "p", "role": "active" },
        { "kind": "graph-node", "node": "j", "role": "active" }
      ]
    },
    {
      "title": "Beziehung als Tabelle anlegen",
      "text": "Die n:m-Beziehung wird zur eigenen Tabelle PROJEKTMITARBEIT. Das Beziehungsattribut Stunden gehört in diese Tabelle.",
      "highlights": [
        { "kind": "graph-node", "node": "m", "role": "active" }
      ]
    },
    {
      "title": "Zwei Verweise zusammenführen",
      "text": "PersNr und ProjNr sind in PROJEKTMITARBEIT Fremdschlüssel und bilden in diesem Beispiel gemeinsam den Primärschlüssel.",
      "highlights": [
        { "kind": "graph-edge", "from": "m", "to": "p", "role": "active" },
        { "kind": "graph-edge", "from": "m", "to": "j", "role": "active" },
        { "kind": "graph-node", "node": "m", "role": "target" }
      ]
    }
  ]
}
```

## Karte: Wide Table für eine Klassenhierarchie
quelle: Kap3-ERM2RM.pdf, Folien 16-18

Eine Wide Table speichert die Klassenhierarchie gemeinsam. Sie enthält die Attribute der verschiedenen Klassen. Für Merkmale, die auf eine Instanz nicht zutreffen, entstehen leere Werte. Die Folien vergleichen diesen Entwurf mit vertikaler und horizontaler Partitionierung sowie voller Redundanz.

## Frage: Wie überführt man eine Entity-Menge mit zusammengesetztem Attribut?
id: entity-abbildung
quelle: Kap3-ERM2RM.pdf, Folie 4

Man legt eine Relation mit Primärschlüssel an und überführt die einzelnen Teilattribute als einfache Attribute.

## Frage: Wie wird eine n:m-Beziehung dargestellt?
id: nm-abbildung
quelle: Kap3-ERM2RM.pdf, Folien 5-6

In einer eigenen Relation mit den Schlüsseln der beteiligten Entity-Relationen als Fremdschlüssel und gegebenenfalls Attributen der Beziehung.

## Frage: Auf welcher Seite wird bei der Abbildung einer n:1-Beziehung der Fremdschlüssel ergänzt?
id: n1-fremdschluessel
quelle: Kap3-ERM2RM.pdf, Folie 8

In der Relation der n-Seite. Er verweist auf den Primärschlüssel der 1-Seite.

## Frage: Wie unterscheiden sich vertikale und horizontale Partitionierung im Beispiel der Generalisierung?
id: partitionierung
quelle: Kap3-ERM2RM.pdf, Folien 13-14

Vertikal liegt eine Instanz in Teilen in ihren Klassentabellen und die ID wird wiederholt. Horizontal liegt sie vollständig und genau einmal in ihrer Hausklasse.

## Aufgabe: Relationales Schema für Lesungen
id: relationen-schema
quelle: Aufgaben_Kap3.pdf, Aufgabe 1a

Eine Lesung hat eine eindeutige Lesungsnummer, einen Titel und ein Datum. Eine Autorin oder ein Autor hat eine eindeutige Personennummer sowie Vor- und Nachnamen. An jeder Lesung können mehrere Personen teilnehmen, und jede Person kann an mehreren Lesungen teilnehmen. Pro Teilnahme wird die Lesezeit gespeichert. Überführe das Modell in Relationen und markiere Primär- und Fremdschlüssel.
