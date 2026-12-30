---
id: relationenalgebra
title: Relationenalgebra und Verbundoperationen
icon: 🔗
---

## Karte: Selektion und Projektion
quelle: Kap5-RelationaleAlgebra.pdf, Folien 3-8

Selektion σ filtert Tupel anhand eines Prädikats. Projektion π wählt Attribute und fasst dabei doppelte Ergebnistupel zusammen. Beide Ergebnisse sind wieder Relationen und können weiterverarbeitet werden.

## Karte: Mengenoperationen und kartesisches Produkt
quelle: Kap5-RelationaleAlgebra.pdf, Folien 9-14

Vereinigung, Durchschnitt und Differenz verlangen vereinigungsverträgliche Relationen. Das kartesische Produkt verbindet jedes Tupel links mit jedem Tupel rechts. Der Ergebnisgrad ist die Summe der beiden Grade.

## Karte: Vom Produkt zum Join
quelle: Kap5-RelationaleAlgebra.pdf, Folien 15-18

Ein Theta-Join filtert Tupelpaare nach einer Bedingung. Beim Equijoin wird Gleichheit geprüft. Der natürliche Verbund verbindet über alle gleich benannten Attribute und führt die gemeinsamen Spalten nur einmal.

## Karte: Semi-Join und Outer Join
quelle: Kap5-RelationaleAlgebra.pdf, Folien 19-24

Ein Semi-Join gibt die Attribute nur einer Seite aus und behält deren Tupel mit Verbundpartner. Ein Outer Join erhält auch Tupel ohne Partner und ergänzt fehlende Werte. Der linke bzw. rechte Outer Join garantiert dies nur für die gewählte Seite.

## Karte: Division beantwortet „für alle“
quelle: Kap5-RelationaleAlgebra.pdf, Folien 25-26

Die Division R ÷ S liefert die Teile der R-Tupel, die mit jedem Tupel aus S vorkommen. Im Lieferbeispiel erfüllt nur L2 alle geforderten Projekt-Teil-Kombinationen.

## Karte: Umbenennen vor dem Verknüpfen
quelle: Kap5-RelationaleAlgebra.pdf, Folien 27-28

Umbenennung kann Namenskonflikte auflösen oder ein geeignetes gemeinsames Attribut schaffen. Im Selbstverbund der Personaltabelle werden die Attribute der Chefseite vor dem Join anders benannt.

## Ablauf: Lieferanten für alle Projekt-Teil-Paare finden
nach: Division beantwortet „für alle“
quelle: Kap5-RelationaleAlgebra.pdf, Folien 25-26

```json
{
  "id": "lieferanten-division",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "Lieferumfang aus dem Folienbeispiel",
        "layout": "table",
        "values": [
          [
            "vorhanden",
            "fehlt",
            "vorhanden"
          ],
          [
            "vorhanden",
            "vorhanden",
            "vorhanden"
          ]
        ],
        "rowLabels": [
          "L1",
          "L2"
        ],
        "colLabels": [
          "P1 / T1",
          "P1 / T2",
          "P2 / T1"
        ]
      }
    ]
  },
  "steps": [
    { "title": "Divisor lesen", "text": "PT fordert alle drei Spalten. Jede steht für ein bestimmtes Projekt-Teil-Paar." },
    {
      "title": "L1 prüfen",
      "text": "L1 liefert P1/T1 und P2/T1. Das fehlende Paar P1/T2 reicht aus, um L1 auszuschließen.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 1, "role": "target" }
      ]
    },
    {
      "title": "Ergebnis bilden",
      "text": "L2 erfüllt jede Spalte. Die Ergebnisspalte der Division enthält allein L2.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 0, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 1, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 2, "role": "result" }
      ]
    }
  ]
}
```

## Frage: Was wählen Selektion und Projektion aus?
id: projektion-selektion
quelle: Kap5-RelationaleAlgebra.pdf, Folien 6-7

Selektion wählt Zeilen mit wahrer Bedingung. Projektion wählt Spalten und entfernt doppelte Ergebnistupel.

## Frage: Welche Spalten bestimmen beim natürlichen Verbund die Gleichheitsbedingung?
id: natural-join
quelle: Kap5-RelationaleAlgebra.pdf, Folie 16

Alle gleich benannten Attribute. Jede gemeinsame Spalte erscheint einmal im Ergebnis.

## Frage: Was unterscheidet Semi-Join und Outer Join?
id: semi-outer
quelle: Kap5-RelationaleAlgebra.pdf, Folien 19-23

Der Semi-Join liefert nur Tupel mit Partner und nur die Attribute einer Seite. Ein Outer Join erhält zusätzlich die Tupel ohne Gegenstück auf der gewählten Seite oder auf beiden Seiten.

## Frage: Welche Frageform entspricht der relationalen Division?
id: division
quelle: Kap5-RelationaleAlgebra.pdf, Folie 25

Welche Tupel der übrigen Attribute haben eine Beziehung zu jedem Tupel der Divisorrelation?

## Aufgabe: Lieferungen für alle geforderten Teile
id: alle-kombinationen
quelle: Kap5-RelationaleAlgebra.pdf, Folien 25-26

GEFORDERT enthält A und B. LIEFERT enthält (L1, A), (L2, A), (L2, B), (L3, B). Welche Lieferanten liefert die Division LIEFERT ÷ GEFORDERT? Bestimme auch das Ergebnisschema.
