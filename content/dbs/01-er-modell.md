---
id: er-modell
title: Entity-Relationship-Modell
icon: 🧩
---

## Karte: Datenbankentwurf und Miniwelt
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 5, 7

Ein Datenbankentwurf bildet einen relevanten Ausschnitt der realen Welt ab und beschreibt dessen logische Datenstruktur. Klassifikation fasst gleichartige Objekte zusammen, Aggregation verbindet Teilobjekte zu einem Ganzen. Generalisierung und Spezialisierung beschreiben Teilmengenbeziehungen mit Vererbung.

## Karte: Entities, Beziehungen und Attribute
tag: def
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 10-12, 16, 18

Eine Entity steht für ein konkretes oder abstraktes Objekt. Gleichartige Entities bilden eine Entity-Menge. Eine Relationship verbindet Entities, etwa einen Studierenden mit einer Vorlesung. Attribute beschreiben Eigenschaften von Entities oder Beziehungen. Ihre Domänen bestimmen, welche Werte zulässig sind.

## Karte: Attributarten und NULL
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 12-13

Ein zusammengesetztes Attribut besteht aus Teilattributen, etwa die Anschrift aus Straße, Ort und Postleitzahl. Ein mehrwertiges Attribut kann mehrere Werte annehmen. NULL steht für einen unbekannten oder nicht möglichen Wert.

## Karte: Schlüsselkandidat und Primärschlüssel
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 14-15

Ein Schlüsselkandidat ist eine minimale Attributmenge, die jedes Entity eindeutig identifiziert. Schlüsselattribute haben keine NULL-Werte. Einer der Kandidaten wird als Primärschlüssel ausgewählt und im ER-Diagramm durch Unterstreichung gekennzeichnet.

## Karte: Kardinalität und Stelligkeit
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 19, 21-26

Binäre Abbildungstypen wie 1:1, 1:n und n:m geben jeweils die maximale Beteiligung an. Eine rekursive Beziehung verbindet Entities derselben Entity-Menge. Bei einer mehrstelligen Beziehung gibt der Abbildungstyp für eine Seite an, wie viele Entities zu einer festen Kombination der übrigen Seiten gehören können.

## Karte: Min-Max-Notation
tag: beispiel
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 27-28

Ein Paar aus Minimum und Maximum beschreibt, wie oft eine Entität an einer Beziehung teilnimmt. Im Folienbeispiel hat eine Partei mindestens sieben Mitglieder, während eine Person in keiner oder höchstens einer Partei Mitglied ist.

## Ablauf: Von einzelnen Teilnahmen zur Relationship-Menge
nach: Entities, Beziehungen und Attribute
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 10-11, 16

```json
{
  "id": "vorlesungsteilnahme",
  "visual": {
    "kind": "graph",
    "directed": false,
    "nodes": [
      { "id": "s1", "label": "s1", "x": 19, "y": 8 },
      { "id": "s2", "label": "s2", "x": 19, "y": 30 },
      { "id": "v1", "label": "v1", "x": 81, "y": 8 },
      { "id": "v3", "label": "v3", "x": 81, "y": 30 }
    ],
    "edges": [
      { "to": "v1", "from": "s1" },
      { "to": "v1", "from": "s2" },
      { "to": "v3", "from": "s2" }
    ]
  },
  "steps": [
    {
      "title": "Zwei Entity-Mengen",
      "text": "Links stehen zwei Studierende, rechts zwei Vorlesungen aus der Abbildung.",
      "highlights": [
        { "kind": "graph-node", "node": "s1", "role": "active" },
        { "kind": "graph-node", "node": "s2", "role": "active" },
        { "kind": "graph-node", "node": "v1", "role": "active" },
        { "kind": "graph-node", "node": "v3", "role": "active" }
      ]
    },
    {
      "title": "Eine Beziehung lesen",
      "text": "Die Kante von s1 zu v1 steht für eine einzelne Vorlesungsteilnahme.",
      "highlights": [
        { "kind": "graph-edge", "from": "s1", "to": "v1", "role": "active" }
      ]
    },
    {
      "title": "Relationship-Menge erkennen",
      "text": "In diesem Ausschnitt gehören die drei markierten Teilnahmen zusammen. s2 nimmt an v1 und v3 teil.",
      "highlights": [
        { "kind": "graph-edge", "from": "s1", "to": "v1", "role": "done" },
        { "kind": "graph-edge", "from": "s2", "to": "v1", "role": "done" },
        { "kind": "graph-edge", "from": "s2", "to": "v3", "role": "done" }
      ]
    }
  ]
}
```

## Karte: Schwache Entity-Mengen
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 33-34

Ein schwaches Entity ist in seiner Existenz von einem anderen Entity abhängig. Seine Identifikation kann den Schlüssel des übergeordneten Entitys zusammen mit einem lokalen Unterscheidungsattribut verwenden.

## Karte: Spezialisierung und Aggregation
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 36-44

Eine Is-A-Beziehung ordnet Entities einer Unterklasse zu und übernimmt Eigenschaften der Oberklasse. Unterklassen können sich überlappen oder disjunkt sein. Die Spezialisierung kann alle Elemente der Oberklasse erfassen oder nur einen Teil. Bei einer Part-of-Beziehung stehen Objekte als Komponenten eines zusammengesetzten Objekts.

## Frage: Wodurch unterscheidet sich eine Entity von einer Entity-Menge?
id: entity-menge
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 10-12

Die Entity steht für ein einzelnes Objekt. Eine Entity-Menge fasst gleichartige Objekte mit gemeinsamen Eigenschaften zusammen.

## Frage: Was legt die Domäne eines Attributs fest?
id: domaene
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 12-13

Sie legt die zulässigen Attributwerte fest.

## Frage: Welche Bedingungen muss ein Schlüsselkandidat erfüllen?
id: schluesselkandidat
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 14-15

Seine Werte identifizieren alle Entities eindeutig. Keine echte Teilmenge erfüllt die Eindeutigkeit. Schlüsselattribute haben keine NULL-Werte.

## Frage: Kann eine Relationship-Menge selbst Attribute haben?
id: beziehungsattribut
quelle: Kap1-Entity-Relationship-Modell.pdf, Folie 18

Ja, zum Beispiel Datum und Note bei einer Prüfung zwischen einer Lehrperson und einem Studierenden.

## Frage: Welche zusätzliche Information liefert die Min-Max-Notation gegenüber 1:n?
id: min-max
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 21, 27-28

Sie erfasst pro Seite auch die Mindestanzahl der Beziehungsinstanzen.

## Aufgabe: ER-Entwurf für ein Kursprogramm
id: er-entwurf-kurse
quelle: Aufgaben_Kap1.pdf, Aufgabe 3

Ein Weiterbildungszentrum organisiert Kurse. Jeder Kurs hat eine eindeutige Kursnummer, einen Titel und genau eine Lehrperson. Lehrpersonen sind durch Personalnummer und Namen erfasst und können mehrere Kurse leiten. Lernende mit eindeutiger Mitgliedsnummer können mehrere Kurse belegen. Jede Belegung hat ein Anmeldedatum. Entwirf die Entity-Mengen, Beziehungen, Attribute, Primärschlüssel und Kardinalitäten.
