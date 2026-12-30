---
id: zufallsvektoren
title: Gemeinsame und marginale Verteilungen
icon: 🧮
---

## Karte: Mehrere Größen zum selben Ergebnis
quelle: Stochastik - Kapitel 10 - Diskrete Zufallsvektoren.pdf, Folien 208-209, 213

Ein Zufallsvektor \(X=(X_1,\ldots,X_n)\) ordnet jedem Ergebnis alle Komponentenwerte zu. Für zwei Komponenten gibt \(\mathbb P(X=x,Y=y)\) an, wie oft das Wertepaar gemeinsam auftritt. Die gemeinsame Verteilung beschreibt alle diese Kombinationen.

## Karte: Randverteilung ausrechnen
quelle: Stochastik - Kapitel 10 - Diskrete Zufallsvektoren.pdf, Folien 210, 212

Die Randverteilung von \(X\) erhält man durch Summieren über alle möglichen Werte der anderen Komponenten. In einer Tabelle mit \(X\) in den Zeilen summiert man horizontal für \(X\) und vertikal für \(Y\).

## Karte: Kopfzahl und Wechsel zählen
quelle: Stochastik - Kapitel 10 - Diskrete Zufallsvektoren.pdf, Folien 211-212

Beim vierfachen Münzwurf zählt \(X\) die Köpfe und \(Y\) die Wechsel von Kopf zu Zahl oder umgekehrt. Die Folge ZKZK hat zwei Köpfe und drei Wechsel. Dieselbe Kombination liefert KZKZ.

## Karte: Randverteilungen und Unabhängigkeit
quelle: Stochastik - Kapitel 10 - Diskrete Zufallsvektoren.pdf, Folien 216-217

Dieselben Randverteilungen können zu verschiedenen gemeinsamen Verteilungen gehören. Bei unabhängigen Variablen ist für jedes Wertepaar die gemeinsame Wahrscheinlichkeit das Produkt der Randwahrscheinlichkeiten.

## Ablauf: Vom Wertepaar zu den Randwahrscheinlichkeiten
nach: Randverteilung ausrechnen
quelle: Stochastik - Kapitel 10 - Diskrete Zufallsvektoren.pdf, Folien 210-212

```json
{
  "id": "muenzwurf-marginalisieren",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "Häufigkeiten unter 16 gleich wahrscheinlichen Folgen",
        "layout": "table",
        "values": [
          [
            1,
            0,
            0,
            0,
            1
          ],
          [
            0,
            2,
            2,
            0,
            4
          ],
          [
            0,
            2,
            2,
            2,
            6
          ],
          [
            0,
            2,
            2,
            0,
            4
          ],
          [
            1,
            0,
            0,
            0,
            1
          ],
          [
            2,
            6,
            6,
            2,
            16
          ]
        ],
        "rowLabels": [
          "0",
          "1",
          "2",
          "3",
          "4",
          "Summe"
        ],
        "colLabels": [
          "0",
          "1",
          "2",
          "3",
          "Summe"
        ],
        "cornerLabel": "Köpfe / Wechsel"
      }
    ]
  },
  "steps": [
    {
      "title": "Wertepaar in der Tabelle finden",
      "text": "Zwei Köpfe und drei Wechsel kommen in zwei Folgen vor. Das Innenfeld beschreibt \\(\\mathbb P(X=2,Y=3)=2/16\\).",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 3, "role": "target" }
      ]
    },
    {
      "title": "Über die Wechsel summieren",
      "text": "Insgesamt haben sechs Folgen zwei Köpfe. Die Zeilensumme ergibt \\(\\mathbb P(X=2)=6/16\\).",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 0, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 1, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 2, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 3, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 4, "role": "result" }
      ]
    },
    {
      "title": "Über die Kopfzahl summieren",
      "text": "Zwei Folgen haben drei Wechsel. Die Spaltensumme ergibt \\(\\mathbb P(Y=3)=2/16\\).",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 3, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 5, "col": 3, "role": "result" }
      ]
    }
  ]
}
```

## Frage: Wie erhältst du \(\mathbb P(X=x)\) aus einer gemeinsamen Verteilung?
id: marginalisieren
quelle: Stochastik - Kapitel 10 - Diskrete Zufallsvektoren.pdf, Folie 210

Summiere \(\mathbb P(X=x,Y=y)\) über alle möglichen \(y\).

## Frage: Wann lässt sich die gemeinsame Wahrscheinlichkeit als Produkt der Ränder bestimmen?
id: rand-zu-gemeinsam
quelle: Stochastik - Kapitel 10 - Diskrete Zufallsvektoren.pdf, Folien 216-217

Bei stochastischer Unabhängigkeit der Komponenten.

## Aufgabe: Gemeinsame Verteilung aufstellen
id: muenzen-drei
quelle: Stochastik - Kapitel 10 - Diskrete Zufallsvektoren.pdf, Folien 211-212

Drei faire Münzwürfe werden erfasst. \(X\) zählt Köpfe und \(Y\) Wechsel. Liste die acht Folgen, erstelle die gemeinsame Verteilung und bestimme die beiden Randverteilungen.
