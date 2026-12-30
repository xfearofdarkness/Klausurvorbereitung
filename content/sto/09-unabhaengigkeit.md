---
id: unabhaengigkeit
title: Stochastische Unabhängigkeit
icon: 🎯
---

## Karte: Prüfung für zwei Ereignisse
quelle: Stochastik - Kapitel 9 - Stochastische Unabhängigkeit.pdf, Folien 187, 190

Bei \(\mathbb P(B)>0\) bedeutet \(\mathbb P(A\mid B)=\mathbb P(A)\), dass die Beobachtung von \(B\) die Wahrscheinlichkeit von \(A\) nicht ändert. Das allgemeine Prüfkriterium ist \(\mathbb P(A\cap B)=\mathbb P(A)\cdot\mathbb P(B)\).

## Karte: Mehr als zwei Ereignisse
quelle: Stochastik - Kapitel 9 - Stochastische Unabhängigkeit.pdf, Folie 191

Bei drei Ereignissen müssen alle drei paarweisen Schnittwahrscheinlichkeiten und zusätzlich der Dreifachschnitt mit den jeweiligen Produkten übereinstimmen. Allgemein gilt der Test für jede Auswahl von mindestens zwei Ereignissen.

## Karte: Komplemente und Sonderfälle
quelle: Stochastik - Kapitel 9 - Stochastische Unabhängigkeit.pdf, Folien 192-194

Sind \(A\) und \(B\) unabhängig, gilt das auch für \(A\) und \(B^c\). Ereignisse mit Wahrscheinlichkeit 0 oder 1 sind von jedem Ereignis unabhängig. Ein Ereignis ist nur in diesen beiden Fällen von sich selbst unabhängig.

## Karte: Vierfeldertafel und Interpretation
quelle: Stochastik - Kapitel 9 - Stochastische Unabhängigkeit.pdf, Folien 195-196, 202-203

Die Innenfelder zeigen Schnittwahrscheinlichkeiten und der Rand die Einzelwahrscheinlichkeiten. Für den Test vergleicht man ein Innenfeld mit dem Produkt seiner Randwerte. Abhängigkeit allein belegt keine Ursache.

## Ablauf: Unabhängigkeit in der Vierfeldertafel prüfen
nach: Vierfeldertafel und Interpretation
quelle: Stochastik - Kapitel 9 - Stochastische Unabhängigkeit.pdf, Folien 202-203

```json
{
  "id": "haarfarbe-tafel",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "G: größer als 1,90 m · B: braune Haare",
        "layout": "table",
        "values": [
          [
            "·",
            "0,42",
            "0,70"
          ],
          [
            "·",
            "·",
            "0,30"
          ],
          [
            "0,40",
            "0,60",
            "1"
          ]
        ],
        "rowLabels": [
          "B",
          "Bᶜ",
          "Summe"
        ],
        "colLabels": [
          "G",
          "Gᶜ",
          "Summe"
        ]
      }
    ]
  },
  "steps": [
    {
      "title": "Vergleichswerte am Rand finden",
      "text": "Für das Gegenereignis \\(G^c\\) gilt \\(0{,}60\\), für \\(B\\) gilt \\(0{,}70\\). Die Punkte stehen für Felder, die für diese Prüfung nicht benötigt werden.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 1, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 2, "role": "target" }
      ]
    },
    {
      "title": "Schnittwahrscheinlichkeit vergleichen",
      "text": "Das Feld \\(B\\cap G^c\\) ist mit \\(0{,}42\\) belegt. Das Produkt der Randwerte ergibt ebenfalls \\(0{,}60\\cdot0{,}70=0{,}42\\).",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 1, "role": "result" }
      ]
    },
    {
      "title": "Ergebnis festhalten",
      "text": "\\(B\\) und \\(G^c\\) sind unabhängig. Damit sind auch \\(B\\) und \\(G\\) unabhängig.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 1, "role": "result" }
      ]
    }
  ]
}
```

## Frage: Welches Produkt muss mit \(\mathbb P(A\cap B)\) übereinstimmen?
id: produkt-test
quelle: Stochastik - Kapitel 9 - Stochastische Unabhängigkeit.pdf, Folie 190

Das Produkt \(\mathbb P(A)\cdot\mathbb P(B)\).

## Frage: Welche zusätzliche Prüfung braucht man bei drei paarweise unabhängigen Ereignissen?
id: paarweise-gemeinsam
quelle: Stochastik - Kapitel 9 - Stochastische Unabhängigkeit.pdf, Folie 191

Die Wahrscheinlichkeit des Schnitts aller drei muss dem Produkt aller drei Einzelwahrscheinlichkeiten entsprechen.

## Frage: Was passiert bei Unabhängigkeit, wenn man \(B\) durch \(B^c\) ersetzt?
id: unabhaengig-komplement
quelle: Stochastik - Kapitel 9 - Stochastische Unabhängigkeit.pdf, Folien 192-193

\(A\) und \(B^c\) sind ebenfalls unabhängig.

## Aufgabe: Eine Vierfeldertafel auswerten
id: vierfeldertafel-auswerten
quelle: Stochastik - Kapitel 9 - Stochastische Unabhängigkeit.pdf, Folien 202-203

Es gilt \(\mathbb P(A)=0{,}25\), \(\mathbb P(B)=0{,}8\) und \(\mathbb P(A^c\cap B)=0{,}58\). Ergänze die Vierfeldertafel und prüfe auf Unabhängigkeit.
