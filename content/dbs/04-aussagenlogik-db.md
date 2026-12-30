---
id: aussagenlogik-db
title: Aussagenlogik für Tabellenfilter
icon: 🔎
---

## Karte: Vom Attributvergleich zur Aussage
quelle: Datenbanksysteme__2026_10_13__Vorlesung_02__Aussagenlogik.pdf, Folien 7-11, 20-23

Vergleiche wie „Telefonnummer &gt; 300“ werden für jedes Tupel ausgewertet. Das Tupel gehört zur Auswahl, wenn der gesamte Ausdruck wahr ist. Bei UND müssen beide Teilaussagen wahr sein, bei ODER reicht mindestens eine.

## Karte: Negation, Implikation und Ausschluss
quelle: Datenbanksysteme__2026_10_13__Vorlesung_02__Aussagenlogik.pdf, Folien 21, 23-25

Negation kehrt einen Wahrheitswert um. Eine Implikation p → q ist ausschließlich bei wahrer Voraussetzung und falscher Folgerung falsch. Bei p ↔ q müssen beide Wahrheitswerte übereinstimmen, bei p ⊕ q müssen sie verschieden sein.

## Karte: Äquivalente Filter erkennen
quelle: Datenbanksysteme__2026_10_13__Vorlesung_02__Aussagenlogik.pdf, Folien 11-13, 30-31

„Lehmann oder Telefonnummer &gt; 300“ liefert das gleiche Ergebnis wie „Wenn nicht Lehmann, dann Telefonnummer &gt; 300“. Grundlage ist p → q ≡ ¬p ∨ q. Mit de Morgan werden beim Negieren einer Klammer ∧ zu ∨ und ∨ zu ∧, zugleich werden die beiden Teilaussagen negiert.

## Karte: Wahrheitstafel als Prüfmethode
quelle: Datenbanksysteme__2026_10_13__Vorlesung_02__Aussagenlogik.pdf, Folien 18, 23-24

Vergleiche für zwei Aussagen alle vier Belegungen. Sind die Ergebniswerte in jeder Zeile gleich, sind die Ausdrücke äquivalent. Dass zwei Filter auf einer Beispieltabelle dieselben Zeilen treffen, ersetzt diese Prüfung nicht.

## Ablauf: Zwei gleichwertige Filter Schritt für Schritt
nach: Äquivalente Filter erkennen
quelle: Datenbanksysteme__2026_10_13__Vorlesung_02__Aussagenlogik.pdf, Folien 11-13, 23-25, 30

```json
{
  "id": "filter-tafel",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "p: Name = Lehmann · q: Telefon > 300",
        "layout": "table",
        "values": [
          [
            0,
            0,
            0,
            0
          ],
          [
            1,
            0,
            1,
            1
          ],
          [
            0,
            1,
            1,
            1
          ],
          [
            1,
            1,
            1,
            1
          ]
        ],
        "colLabels": [
          "p",
          "q",
          "p ∨ q",
          "¬p → q"
        ]
      }
    ]
  },
  "steps": [
    {
      "title": "Falsche Zeile zuerst",
      "text": "Wenn der Name kein Lehmann ist und die Nummer höchstens 300 beträgt, verwerfen beide Filter die Zeile.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 2, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 3, "role": "target" }
      ]
    },
    {
      "title": "Zwei unterschiedliche Wege zur Auswahl",
      "text": "Ein passender Name genügt auch bei kleiner Nummer. Umgekehrt reicht eine große Nummer bei anderem Namen.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 2, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 3, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 2, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 3, "role": "target" }
      ]
    },
    {
      "title": "Ganze Wahrheitstafel vergleichen",
      "text": "Beide Ergebnisspalten stimmen in allen vier Fällen überein. Die beiden Filter sind äquivalent.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 2, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 3, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 2, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 3, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 2, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 3, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 3, "col": 2, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 3, "col": 3, "role": "result" }
      ]
    }
  ]
}
```

## Frage: Wann ist p → q falsch?
id: implikation
quelle: Datenbanksysteme__2026_10_13__Vorlesung_02__Aussagenlogik.pdf, Folien 23-25

Wenn p wahr und q falsch ist.

## Frage: Wie steht die Negation einer Konjunktion ohne äußere Klammer?
id: demorgan-db
quelle: Datenbanksysteme__2026_10_13__Vorlesung_02__Aussagenlogik.pdf, Folien 30-31

¬(p ∧ q) ≡ ¬p ∨ ¬q.

## Frage: Wann ist p ⊕ q wahr?
id: xor-db
quelle: Datenbanksysteme__2026_10_13__Vorlesung_02__Aussagenlogik.pdf, Folie 23

Wenn genau eine der beiden Aussagen wahr ist.

## Aufgabe: Gleichwertige Tabellenfilter prüfen
id: filter-pruefen
quelle: Datenbanksysteme__2026_10_13__Vorlesung_02__Aussagenlogik.pdf, Folien 10-13, 23-24

Setze p für „Ort ist Köthen“ und q für „Anzahl ist größer als 20“. Vergleiche die Filter ¬p → q und p ∨ q anhand einer Wahrheitstafel. Bei welchen der vier Belegungen wird das Tupel ausgewählt?
