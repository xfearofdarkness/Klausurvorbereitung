---
id: stetige-zufallsvariablen
title: Dichte, Gleich- und Normalverteilung
icon: 📐
---

## Karte: Von Einzelwerten zu Intervallen
quelle: Stochastik - Kapitel 14 - Stetige Zufallsvariablen.pdf, Folien 288-289, 292-293

Bei einer Verteilung mit Dichte gilt \(\mathbb P(X=x)=0\). Für die Wahrscheinlichkeit bis \(x\) integriert man die Dichte: \(F(x)=\int_{-\infty}^x f(t)\,dt\). Für das Intervall \((a,b]\) wird \(F(a)\) von \(F(b)\) abgezogen. Eingeschlossene Endpunkte ändern diese Wahrscheinlichkeit nicht.

## Karte: Dichte als Fläche lesen
quelle: Stochastik - Kapitel 14 - Stetige Zufallsvariablen.pdf, Folien 299-300

Eine Dichte ist nichtnegativ. Die gesamte Fläche darunter ist 1. Die Wahrscheinlichkeit zwischen \(a\) und \(b\) ist die Fläche \(\int_a^b f(x)\,dx\).

## Karte: Erwartungswert und Streuung
quelle: Stochastik - Kapitel 14 - Stetige Zufallsvariablen.pdf, Folien 302-307

Im stetigen Fall ersetzen Integrale die gewichteten Summen. Der Erwartungswert ist \(\int_{-\infty}^{\infty}x\cdot f_X(x)\,dx\). Für die Varianz wird \((x-\mathbb E(X))^2\) mit der Dichte gewichtet. Beim gleichverteilten Winkel von 0 bis 180 Grad ergeben sich 90 Grad Erwartungswert und 2700 Quadratgrad Varianz.

## Karte: Gleichverteilung
quelle: Stochastik - Kapitel 14 - Stetige Zufallsvariablen.pdf, Folien 309-312

Auf \([a,b]\) ist die Dichte konstant \(1/(b-a)\), außerhalb ist sie null. Die Verteilungsfunktion wächst zwischen \(a\) und \(b\) linear von 0 auf 1. Erwartungswert und Varianz sind \(\frac{a+b}{2}\) und \(\frac{(b-a)^2}{12}\).

## Karte: Standardnormalverteilung
quelle: Stochastik - Kapitel 14 - Stetige Zufallsvariablen.pdf, Folien 315-320

Die Glockenkurve heißt \(\phi\), ihre Verteilungsfunktion \(\Phi\). Erwartungswert und Varianz sind 0 und 1. Mit \(\Phi(-x)=1-\Phi(x)\) lassen sich Werte für negative Argumente aus der Tabelle ableiten.

## Karte: Standardisieren und Quantile finden
quelle: Stochastik - Kapitel 14 - Stetige Zufallsvariablen.pdf, Folien 322-326, 330-333

Aus \(X\sim\mathcal N(\mu,\sigma^2)\) erhält man durch \(Z=(X-\mu)/\sigma\) eine Standardnormalverteilung. Für ein Quantil liest man zuerst den passenden Standardwert aus \(\Phi\) ab und rechnet auf \(X\) zurück.

## Karte: Binomialverteilung annähern
quelle: Stochastik - Kapitel 14 - Stetige Zufallsvariablen.pdf, Folien 335-336

Die Folien verwenden für seltene Erfolge die Poisson-Näherung. Ist \(np(1-p)>9\), zeigen sie eine Normalapproximation mit \(\mu=np\) und \(\sigma=\sqrt{np(1-p)}\). Beim kumulierten Ereignis \(X\le k\) wird die Stetigkeitskorrektur \(k+0{,}5\) eingesetzt.

## Ablauf: Normalverteilte Nachfrage standardisieren
nach: Standardisieren und Quantile finden
quelle: Stochastik - Kapitel 14 - Stetige Zufallsvariablen.pdf, Folien 323, 326, 330-331

```json
{
  "id": "bedarf-standardisieren",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "Monatsnachfrage in 1000 Litern",
        "layout": "table",
        "values": [
          [
            "Grenze",
            "324"
          ],
          [
            "Mittelwert",
            "347"
          ],
          [
            "Standardabweichung",
            "23"
          ],
          [
            "Standardwert",
            "−1"
          ],
          [
            "Wahrscheinlichkeit",
            "0,1587"
          ]
        ],
        "colLabels": [
          "Größe",
          "Wert"
        ]
      }
    ]
  },
  "steps": [
    {
      "title": "Streuung in der passenden Einheit bestimmen",
      "text": "Bei Varianz 529 ist die Standardabweichung \\(\\sqrt{529}=23\\).",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 0, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 1, "role": "target" }
      ]
    },
    {
      "title": "Grenze standardisieren",
      "text": "\\((324-347)/23=-1\\). Die Absatzgrenze liegt eine Standardabweichung unter dem Mittelwert.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 1, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 1, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 1, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 3, "col": 1, "role": "result" }
      ]
    },
    {
      "title": "Auf der Verteilung ablesen",
      "text": "\\(\\Phi(-1)=1-\\Phi(1)\\approx0{,}1587\\). In etwa 16 % der Monate liegt der Absatz bei höchstens 324.000 Litern.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 4, "col": 1, "role": "result" }
      ]
    }
  ]
}
```

## Frage: Wie erhältst du eine Intervallwahrscheinlichkeit aus Dichte oder Verteilungsfunktion?
id: intervall-dichte
quelle: Stochastik - Kapitel 14 - Stetige Zufallsvariablen.pdf, Folien 293, 300

Integriere die Dichte von \(a\) bis \(b\) oder bilde \(F(b)-F(a)\).

## Frage: Welche Dichte hat die Gleichverteilung auf \([a,b]\)?
id: uniform-modell
quelle: Stochastik - Kapitel 14 - Stetige Zufallsvariablen.pdf, Folien 309-311

Innerhalb des Intervalls \(1/(b-a)\), außerhalb 0.

## Frage: Wie berechnest du \(\mathbb P(X\le x)\) für eine normalverteilte Variable aus der Standardtabelle?
id: normal-standardisieren
quelle: Stochastik - Kapitel 14 - Stetige Zufallsvariablen.pdf, Folien 318, 323, 326

Standardisiere mit \(z=(x-\mu)/\sigma\) und lies \(\Phi(z)\) ab.

## Aufgabe: Wartezeit modellieren
id: buswartezeit
quelle: Stochastik - Kapitel 14 - Stetige Zufallsvariablen.pdf, Folien 311-312

Ein Bus kommt alle 24 Minuten. Modelliert wird die Wartezeit als gleichverteilt zwischen 0 und 24 Minuten. Bestimme den Erwartungswert und die Wahrscheinlichkeit, mehr als 15 Minuten warten zu müssen.

## Aufgabe: Schwellenwert standardisieren
id: normal-schwelle
quelle: Stochastik - Kapitel 14 - Stetige Zufallsvariablen.pdf, Folien 318, 323, 326, 330-331

Ein normalverteilter Monatswert hat Mittelwert 260 und Varianz 400. Bestimme die Wahrscheinlichkeit, dass der Wert höchstens 240 beträgt.
