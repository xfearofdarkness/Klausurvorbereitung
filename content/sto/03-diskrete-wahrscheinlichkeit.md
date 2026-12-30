---
id: diskrete-wahrscheinlichkeit
title: Diskrete Wahrscheinlichkeitsräume
icon: 🎲
---

## Karte: Wahrscheinlichkeitsraum
tag: def
quelle: Stochastik - Kapitel 3 - Diskrete Wahrscheinlichkeitsräume.pdf, Folie 51

Ein diskreter Wahrscheinlichkeitsraum \((\Omega,\mathbb P)\) hat einen nichtleeren elementaren Grundraum. Die Kolmogorow-Axiome verlangen \(\mathbb P(A)\ge 0\), \(\mathbb P(\Omega)=1\) sowie die Additivität über abzählbar viele paarweise disjunkte Ereignisse.

## Karte: Einzelwahrscheinlichkeiten
quelle: Stochastik - Kapitel 3 - Diskrete Wahrscheinlichkeitsräume.pdf, Folien 52-53

Die Einzelwahrscheinlichkeiten \(p_i=p(\omega_i)\) liegen zwischen 0 und 1 und summieren sich zu 1. Für ein Ereignis \(A\) gilt \(\mathbb P(A)=\sum_{\omega_i\in A}p(\omega_i)\).

## Karte: Unmögliches Ereignis und Gegenereignis
tag: formel
quelle: Stochastik - Kapitel 3 - Diskrete Wahrscheinlichkeitsräume.pdf, Folie 55

\(\mathbb P(\emptyset)=0\). Da \(A\) und \(A^c\) den Grundraum disjunkt aufteilen, gilt \(\mathbb P(A^c)=1-\mathbb P(A)\).

## Karte: Wahrscheinlichkeit einer Vereinigung
tag: formel
quelle: Stochastik - Kapitel 3 - Diskrete Wahrscheinlichkeitsräume.pdf, Folie 56

\[\mathbb P(A\cup B)=\mathbb P(A)+\mathbb P(B)-\mathbb P(A\cap B)\] Der Durchschnitt wird abgezogen, weil seine Ergebnisse in beiden Summanden vorkommen.

## Karte: Laplace-Modell
tag: beispiel
quelle: Stochastik - Kapitel 3 - Diskrete Wahrscheinlichkeitsräume.pdf, Folien 58-59

Bei endlichem \(\Omega\) mit gleich wahrscheinlichen Ergebnissen gilt \(\mathbb P(A)=\frac{\lvert A\rvert}{\lvert\Omega\rvert}\). Beim zweifachen fairen Würfelwurf gibt es 36 geordnete Paare. Vier davon ergeben die Summe 5, also ist \(\mathbb P(X=5)=\frac19\).

## Ablauf: Vier Wege zur Augensumme fünf
nach: Laplace-Modell
quelle: Stochastik - Kapitel 3 - Diskrete Wahrscheinlichkeitsräume.pdf, Folien 58-60

```json
{
  "id": "augensummen-fuenf",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "Augensummen zweier Würfel",
        "layout": "table",
        "values": [
          [
            2,
            3,
            4,
            5,
            6,
            7
          ],
          [
            3,
            4,
            5,
            6,
            7,
            8
          ],
          [
            4,
            5,
            6,
            7,
            8,
            9
          ],
          [
            5,
            6,
            7,
            8,
            9,
            10
          ],
          [
            6,
            7,
            8,
            9,
            10,
            11
          ],
          [
            7,
            8,
            9,
            10,
            11,
            12
          ]
        ],
        "rowLabels": [
          1,
          2,
          3,
          4,
          5,
          6
        ],
        "colLabels": [
          1,
          2,
          3,
          4,
          5,
          6
        ],
        "cornerLabel": "1. / 2."
      }
    ]
  },
  "steps": [
    { "title": "Ergebnisse zählen", "text": "Zeile und Spalte bestimmen das geordnete Paar. Es gibt 36 gleich wahrscheinliche Paare." },
    {
      "title": "Summe fünf finden",
      "text": "Die Paare \\((1,4),(2,3),(3,2),(4,1)\\) haben die gesuchte Augensumme.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 3, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 2, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 1, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 3, "col": 0, "role": "target" }
      ]
    },
    {
      "title": "Wahrscheinlichkeiten ablesen",
      "text": "Vier Paare von 36 ergeben \\(\\mathbb P(X=5)=\\frac19\\). Bei Summe zwölf gibt es das einzelne Paar \\((6,6)\\) mit Wahrscheinlichkeit \\(\\frac1{36}\\).",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 3, "role": "done" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 2, "role": "done" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 1, "role": "done" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 3, "col": 0, "role": "done" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 5, "col": 5, "role": "result" }
      ]
    }
  ]
}
```

## Frage: Welche drei Axiome muss das Wahrscheinlichkeitsmaß erfüllen?
id: kolmogorow-axiome
quelle: Stochastik - Kapitel 3 - Diskrete Wahrscheinlichkeitsräume.pdf, Folie 51

Nichtnegativität, Normierung \(\mathbb P(\Omega)=1\) und abzählbare Additivität für paarweise disjunkte Ereignisse.

## Frage: Wie berechnet man \(\mathbb P(A)\) aus Einzelwahrscheinlichkeiten?
id: ereigniswahrscheinlichkeit
quelle: Stochastik - Kapitel 3 - Diskrete Wahrscheinlichkeitsräume.pdf, Folie 52

Man addiert \(p(\omega_i)\) für alle \(\omega_i\in A\).

## Frage: Wie berechnet man die Wahrscheinlichkeit von \(A\cup B\)?
id: vereinigungsregel
quelle: Stochastik - Kapitel 3 - Diskrete Wahrscheinlichkeitsräume.pdf, Folie 56

\(\mathbb P(A)+\mathbb P(B)-\mathbb P(A\cap B)\).

## Frage: Wann gilt \(\mathbb P(A)=\frac{\lvert A\rvert}{\lvert\Omega\rvert}\) für jedes Ereignis?
id: laplace-modell
quelle: Stochastik - Kapitel 3 - Diskrete Wahrscheinlichkeitsräume.pdf, Folie 58

Wenn \(\Omega\) endlich ist und alle Einzelergebnisse gleich wahrscheinlich sind.

## Aufgabe: Augensummen zweier Würfel
id: laplace-augensumme
quelle: Stochastik - Kapitel 3 - Diskrete Wahrscheinlichkeitsräume.pdf, Folien 58-59

Wirf zwei faire vierseitige Würfel mit den Augenzahlen 1 bis 4. Gib den Grundraum der geordneten Paare an und bestimme die Wahrscheinlichkeit der Augensumme 6 sowie die Wahrscheinlichkeit ihres Gegenereignisses.
