---
id: erwartungswert
title: Erwartungswert diskreter Zufallsvariablen
icon: ⚖️
---

## Karte: Gewichtetes Mittel
quelle: Stochastik - Kapitel 11 - Erwartungswert diskreter Zufallsvariablen.pdf, Folien 221, 226

Der Erwartungswert gewichtet jede Ausprägung \(x_i\) mit ihrer Wahrscheinlichkeit \(p_i\). \[\mathbb E(X)=\sum_{i=1}^{\infty}x_i\cdot p_i\] Im endlichen gleichverteilten Fall wird daraus das arithmetische Mittel der gleich wahrscheinlichen Werte.

## Karte: Gewinn über viele Versuche
quelle: Stochastik - Kapitel 11 - Erwartungswert diskreter Zufallsvariablen.pdf, Folie 222

Beim Würfelspiel zahlt eine Sechs 10 € aus. Die fünf übrigen Seiten zahlen 0 €. Der Erwartungswert beträgt \(10\cdot\frac16+0\cdot\frac56\approx1{,}67\) Euro.

## Karte: Rechenregeln
quelle: Stochastik - Kapitel 11 - Erwartungswert diskreter Zufallsvariablen.pdf, Folien 223-225

Beträge können vor oder nach dem Mitteln skaliert werden: \(\mathbb E(aX)=a\mathbb E(X)\). Die Erwartungswerte einer Summe werden addiert. Die Multiplikation \(\mathbb E(XY)=\mathbb E(X)\cdot\mathbb E(Y)\) gilt bei unabhängigen Variablen mit existierenden Erwartungswerten.

## Karte: Erwartungswerte gebräuchlicher Verteilungen
quelle: Stochastik - Kapitel 11 - Erwartungswert diskreter Zufallsvariablen.pdf, Folien 232-236

Im Bernoulli-Modell ist der Erwartungswert \(p\), in der geometrischen Verteilung \(1/p\), in der Binomialverteilung \(np\). Beim Ziehen ohne Zurücklegen ergibt sich \(nM/N\). Für Poisson ist es \(\lambda\).

## Karte: Gewinn und Verlust getrennt gewichten
quelle: Stochastik - Kapitel 11 - Erwartungswert diskreter Zufallsvariablen.pdf, Folien 237-238

Beim Lampenbeispiel bringt eine intakte Lampe 1,70 €, eine defekte Lampe kostet netto 4,70 €. Mit Wahrscheinlichkeiten 0,915 und 0,085 ergibt das einen erwarteten Gewinn von 1,156 €.

## Ablauf: Aus Auszahlung und Chance den Mittelwert bilden
nach: Gewinn über viele Versuche
quelle: Stochastik - Kapitel 11 - Erwartungswert diskreter Zufallsvariablen.pdf, Folien 221-222

```json
{
  "id": "wuerfel-auszahlung",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "Würfelspiel aus der Vorlesung",
        "layout": "table",
        "values": [
          [
            "0 €",
            "5/6",
            "0 €"
          ],
          [
            "10 €",
            "1/6",
            "10/6 €"
          ]
        ],
        "rowLabels": [
          "keine Sechs",
          "Sechs"
        ],
        "colLabels": [
          "Gewinn",
          "Chance",
          "Beitrag"
        ]
      }
    ]
  },
  "steps": [
    {
      "title": "Auszahlungen gruppieren",
      "text": "Nur die Sechs zahlt 10 €. Alle übrigen Augenzahlen gehören zur Auszahlung 0 €.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 0, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 0, "role": "target" }
      ]
    },
    {
      "title": "Mit der Chance gewichten",
      "text": "Die Wahrscheinlichkeit 1/6 macht aus der Auszahlung von 10 € einen Beitrag von 10/6 €. Der andere Beitrag bleibt 0 €.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 2, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 2, "role": "target" }
      ]
    },
    {
      "title": "Beiträge addieren",
      "text": "Über viele gleichartige Spiele entspricht die erwartete Auszahlung rund 1,67 € pro Spiel.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 2, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 2, "role": "result" }
      ]
    }
  ]
}
```

## Frage: Wie berechnet man einen diskreten Erwartungswert?
id: erwartungswert-bilden
quelle: Stochastik - Kapitel 11 - Erwartungswert diskreter Zufallsvariablen.pdf, Folie 221

Multipliziere jeden möglichen Wert mit seiner Wahrscheinlichkeit und addiere die Produkte.

## Frage: Welche Rechenregel für Erwartungswerte setzt Unabhängigkeit voraus?
id: linear-produkt
quelle: Stochastik - Kapitel 11 - Erwartungswert diskreter Zufallsvariablen.pdf, Folien 223-225

Das Produkt der einzelnen Erwartungswerte ersetzt den Erwartungswert des Produkts bei Unabhängigkeit. Für das Addieren ist diese Voraussetzung nicht nötig.

## Aufgabe: Gewinn vor dem Spiel bewerten
id: fairer-wuerfelgewinn
quelle: Stochastik - Kapitel 11 - Erwartungswert diskreter Zufallsvariablen.pdf, Folie 222

Ein fairer Würfel zahlt bei einer Fünf oder Sechs je 9 € aus, sonst 0 €. Das Spiel kostet 4 €. Wie groß ist der erwartete Nettogewinn?
