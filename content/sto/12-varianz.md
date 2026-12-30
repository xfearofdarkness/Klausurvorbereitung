---
id: varianz
title: Varianz und Standardabweichung
icon: 📏
---

## Karte: Streuung trotz gleichen Mittels
quelle: Stochastik - Kapitel 12 - Varianz und Standardabweichung diskreter Zufallsvariablen.pdf, Folien 240-241

Zwei Verteilungen können denselben Erwartungswert und verschieden breite Streuungen haben. Die Varianz mittelt die quadrierten Abweichungen vom Erwartungswert. Die Standardabweichung ist ihre Quadratwurzel.

## Karte: Zwei Wege zur Varianz
quelle: Stochastik - Kapitel 12 - Varianz und Standardabweichung diskreter Zufallsvariablen.pdf, Folien 241, 244

\[\mathbb V(X)=\mathbb E((X-\mathbb E(X))^2)\] Der Verschiebungssatz liefert dieselbe Größe als \(\mathbb E(X^2)-(\mathbb E(X))^2\). Beim zweiten Weg wird zuerst der Erwartungswert der quadrierten Werte berechnet.

## Karte: Wegzeiten vergleichen
quelle: Stochastik - Kapitel 12 - Varianz und Standardabweichung diskreter Zufallsvariablen.pdf, Folien 245-246

Für 8, 7, 9, 10 und 6 Minuten ist der Mittelwert 8. Die quadrierten Abweichungen sind 0, 1, 1, 4 und 4. Ihr Mittel ist \(2\,\mathrm{min}^2\), die Standardabweichung etwa \(1{,}41\,\mathrm{min}\).

## Karte: Verschieben, skalieren und addieren
quelle: Stochastik - Kapitel 12 - Varianz und Standardabweichung diskreter Zufallsvariablen.pdf, Folien 248-249

Es gilt \(\mathbb V(X)\ge0\). Die Varianz ist genau dann null, wenn \(X\) fast sicher dem Erwartungswert entspricht. \(\mathbb V(aX+b)=a^2\mathbb V(X)\). Für unabhängige Zufallsvariablen addieren sich die Varianzen bei der Summe.

## Karte: Varianzen wichtiger Verteilungen
quelle: Stochastik - Kapitel 12 - Varianz und Standardabweichung diskreter Zufallsvariablen.pdf, Folien 250-255

Für Bernoulli gilt \(p(1-p)\), für geometrisch \((1-p)/p^2\), für binomial \(np(1-p)\) und für Poisson \(\lambda\). Für hypergeometrische Ziehungen steht zusätzlich der Korrekturfaktor \((N-n)/(N-1)\) neben \(n\cdot\frac MN\cdot(1-\frac MN)\).

## Ablauf: Streuung der Wegzeit berechnen
nach: Wegzeiten vergleichen
quelle: Stochastik - Kapitel 12 - Varianz und Standardabweichung diskreter Zufallsvariablen.pdf, Folien 245-246

```json
{
  "id": "wege-abweichung",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "Fünf gleich gewichtete Wegzeiten",
        "layout": "table",
        "values": [
          [
            8,
            7,
            9,
            10,
            6
          ],
          [
            0,
            -1,
            1,
            2,
            -2
          ],
          [
            0,
            1,
            1,
            4,
            4
          ]
        ],
        "rowLabels": [
          "Minuten",
          "Abweichung",
          "Quadrat"
        ],
        "colLabels": [
          "1",
          "2",
          "3",
          "4",
          "5"
        ]
      }
    ]
  },
  "steps": [
    {
      "title": "Mittelwert finden",
      "text": "Die fünf Zeiten ergeben zusammen 40 Minuten und haben das Mittel 8 Minuten.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 0, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 1, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 2, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 3, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 4, "role": "target" }
      ]
    },
    {
      "title": "Um den Mittelwert zentrieren",
      "text": "Jede Zeit wird um 8 Minuten verschoben. So werden die Abweichungen zum selben Bezugspunkt vergleichbar.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 0, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 1, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 2, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 3, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 4, "role": "target" }
      ]
    },
    {
      "title": "Quadrate mitteln und Wurzel ziehen",
      "text": "Die Quadrate summieren sich zu 10. Das ergibt Varianz \\(2\\,\\mathrm{min}^2\\) und Standardabweichung \\(\\sqrt2\\,\\mathrm{min}\\approx 1{,}41\\,\\mathrm{min}\\).",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 0, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 1, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 2, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 3, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 4, "role": "result" }
      ]
    }
  ]
}
```

## Frage: Wie hängt die Standardabweichung mit der Varianz zusammen?
id: varianz-standardabweichung
quelle: Stochastik - Kapitel 12 - Varianz und Standardabweichung diskreter Zufallsvariablen.pdf, Folie 241

Sie ist die Quadratwurzel der Varianz und wird in der Einheit der Zufallsgröße angegeben.

## Frage: Wie lautet der Verschiebungssatz?
id: verschiebungssatz
quelle: Stochastik - Kapitel 12 - Varianz und Standardabweichung diskreter Zufallsvariablen.pdf, Folie 244

\(\mathbb V(X)=\mathbb E(X^2)-(\mathbb E(X))^2\).

## Frage: Was bewirken Multiplikation mit \(a\) und Addition von \(b\) bei der Varianz?
id: varianz-transformation
quelle: Stochastik - Kapitel 12 - Varianz und Standardabweichung diskreter Zufallsvariablen.pdf, Folien 248-249

Der konstante Summand ändert sie nicht. Die Multiplikation multipliziert die Varianz mit \(a^2\).

## Aufgabe: Fahrzeiten auswerten
id: fahrzeit-streuung
quelle: Stochastik - Kapitel 12 - Varianz und Standardabweichung diskreter Zufallsvariablen.pdf, Folien 245-246

Für fünf gleich gewichtete Tage wurden 11, 9, 8, 12 und 10 Minuten gemessen. Bestimme Mittelwert, quadrierte Abweichungen, Varianz und Standardabweichung.
