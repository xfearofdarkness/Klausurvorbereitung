---
id: diskrete-verteilungen
title: Diskrete Verteilungen und Modellwahl
icon: 📊
---

## Karte: Wahrscheinlichkeitsfunktion und Verteilungsfunktion
quelle: Stochastik - Kapitel 6 - Wichtige diskrete Verteilungen.pdf, Folien 116-120

\(f(x)=\mathbb P(X=x)\) liefert Einzelwahrscheinlichkeiten. Sie sind nichtnegativ und summieren sich zu 1. \(F(x)=\mathbb P(X\le x)\) sammelt alle Einzelwahrscheinlichkeiten bis einschließlich \(x\). Für ein Intervall gilt \(\mathbb P(x<X\le y)=F(y)-F(x)\).

<table>
  <caption>Einfacher fairer Würfelwurf</caption>
  <thead>
    <tr><th scope="col">Augenzahl x</th><th scope="col">f(x)</th><th scope="col">F(x)</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>1/6</td><td>1/6</td></tr>
    <tr><td>2</td><td>1/6</td><td>2/6</td></tr>
    <tr><td>3</td><td>1/6</td><td>3/6</td></tr>
    <tr><td>4</td><td>1/6</td><td>4/6</td></tr>
    <tr><td>5</td><td>1/6</td><td>5/6</td></tr>
    <tr><td>6</td><td>1/6</td><td>1</td></tr>
  </tbody>
</table>

## Karte: Bernoulli-Verteilung
quelle: Stochastik - Kapitel 6 - Wichtige diskrete Verteilungen.pdf, Folien 121-123

Ein Versuch hat Erfolg \(X=1\) mit Wahrscheinlichkeit \(p\) und Misserfolg \(X=0\) mit \(1-p\). Beim Würfelwurf kann das Ereignis „eine Sechs fällt“ als Erfolg codiert werden.

## Karte: Geometrische Verteilung
quelle: Stochastik - Kapitel 6 - Wichtige diskrete Verteilungen.pdf, Folien 124, 127-129

Gezählt werden unabhängige Versuche <b>bis einschließlich des ersten Erfolgs</b>. Für \(k\) Versuche fallen zunächst \(k-1\) Misserfolge an. \(\mathrm{Geo}_p(X=k)=(1-p)^{k-1}\cdot p\). Die kumulierte Wahrscheinlichkeit für ganze \(x\ge1\) lautet \(1-(1-p)^x\).

## Karte: Binomialverteilung
quelle: Stochastik - Kapitel 6 - Wichtige diskrete Verteilungen.pdf, Folien 131, 134-135

Die Zahl der Erfolge aus \(n\) unabhängigen Versuchen mit konstantem \(p\) ist binomialverteilt. \[\mathrm{Bin}_{n,p}(X=k)=\binom nk(1-p)^{n-k}\cdot p^k\] Der Binomialkoeffizient zählt die möglichen Positionen der Treffer. Beim Folienbeispiel mit zehn Elfmetern und \(p=0{,}6\) liegt die Wahrscheinlichkeit für genau drei Treffer bei etwa 4 %.

## Karte: Hypergeometrische Verteilung
quelle: Stochastik - Kapitel 6 - Wichtige diskrete Verteilungen.pdf, Folien 136-137, 140

Aus \(N\) Elementen, davon \(M\) der gesuchten Art, werden \(n\) Elemente ohne Zurücklegen gezogen. \[\mathrm{Hyp}_{n,N,M}(X=k)=\frac{\binom Mk\cdot\binom{N-M}{n-k}}{\binom Nn}\] Im Skatbeispiel kommen drei Asse aus vier und sieben andere Karten aus 28 zusammen.

## Karte: Poisson-Verteilung
quelle: Stochastik - Kapitel 6 - Wichtige diskrete Verteilungen.pdf, Folien 141, 145, 147, 150

Die Verteilung nutzt die mittlere Anzahl \(\lambda\) unabhängiger Ereignisse in einem Intervall. \(\mathrm{Poi}_{\lambda}(X=k)=e^{-\lambda}\cdot\frac{\lambda^k}{k!}\). Bei sechs erwarteten Anrufen pro Minute ist ein Intervall ohne Anruf etwa zu 0,25 % wahrscheinlich. Für große \(n\) und kleine \(p\) verwenden die Folien \(\lambda=n\cdot p\) als Näherung der Binomialverteilung.

## Ablauf: Genau drei Treffer aus zehn Versuchen
nach: Binomialverteilung
quelle: Stochastik - Kapitel 6 - Wichtige diskrete Verteilungen.pdf, Folien 131, 134-135

```json
{
  "id": "binomial-treffer",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "Bestandteile der Binomialwahrscheinlichkeit",
        "layout": "table",
        "values": [
          [
            "3 Treffer",
            "0,6³"
          ],
          [
            "7 Fehlversuche",
            "0,4⁷"
          ],
          [
            "Positionen der Treffer",
            "C(10, 3)"
          ]
        ],
        "colLabels": [
          "Teil",
          "Faktor"
        ]
      }
    ]
  },
  "steps": [
    {
      "title": "Treffer und Fehlschüsse trennen",
      "text": "Bei genau drei Treffern sind sieben der zehn Schüsse Fehlversuche.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 0, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 0, "role": "target" }
      ]
    },
    {
      "title": "Positionen berücksichtigen",
      "text": "\\(\\binom{10}{3}\\) zählt, welche drei der zehn Positionen Treffer sind.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 0, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 1, "role": "target" }
      ]
    },
    {
      "title": "Wahrscheinlichkeit ausrechnen",
      "text": "\\(\\binom{10}{3}\\cdot0{,}4^7\\cdot0{,}6^3\\approx0{,}04\\). Genau drei Treffer treten im Modell in etwa 4 % der Durchgänge auf.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 1, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 1, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 1, "role": "result" }
      ]
    }
  ]
}
```

## Frage: Was ist der Unterschied zwischen \(f(x)\) und \(F(x)\)?
id: einzeln-kumuliert
quelle: Stochastik - Kapitel 6 - Wichtige diskrete Verteilungen.pdf, Folien 117-118

\(f(x)\) ist die Wahrscheinlichkeit des einzelnen Wertes. \(F(x)\) summiert die Wahrscheinlichkeiten aller Werte bis einschließlich \(x\).

## Frage: Welche Zufallsgröße misst die geometrische, welche die binomiale Verteilung?
id: geometrisch-binomial
quelle: Stochastik - Kapitel 6 - Wichtige diskrete Verteilungen.pdf, Folien 124, 131

Geometrisch zählt Versuche bis zum ersten Erfolg. Binomial zählt Erfolge in einer festgelegten Anzahl unabhängiger Versuche.

## Frage: Was unterscheidet die hypergeometrische Ziehsituation von unabhängigen Wiederholungen?
id: hypergeometrisch
quelle: Stochastik - Kapitel 6 - Wichtige diskrete Verteilungen.pdf, Folie 136

Es wird ohne Zurücklegen gezogen. Die Grundgesamtheit enthält zwei Gruppen.

## Frage: Wofür steht \(\lambda\) bei Poisson und bei der Binomialapproximation?
id: poisson-parameter
quelle: Stochastik - Kapitel 6 - Wichtige diskrete Verteilungen.pdf, Folien 141, 150

Es ist die mittlere Ereigniszahl im betrachteten Intervall. Bei der Approximation setzt man \(\lambda=n\cdot p\).

## Aufgabe: Erfolge und Gegenereignis
id: treffer-verteilung
quelle: Stochastik - Kapitel 6 - Wichtige diskrete Verteilungen.pdf, Folien 131, 135

Eine Spielerin trifft in acht unabhängigen Versuchen jeweils mit Wahrscheinlichkeit \(0{,}7\). Bestimme die Wahrscheinlichkeit für genau fünf Treffer sowie für mindestens einen Fehlversuch.

## Aufgabe: Treffer ohne Zurücklegen
id: ohne-zuruecklegen
quelle: Stochastik - Kapitel 6 - Wichtige diskrete Verteilungen.pdf, Folien 136, 140

Unter 24 Spielkarten sind sechs markiert. Du ziehst sieben Karten ohne Zurücklegen. Wie wahrscheinlich ziehst du genau zwei markierte Karten?
