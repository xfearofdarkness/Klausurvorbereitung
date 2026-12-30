---
id: kollisionsprobleme
title: Kollisionen und Geburtstage
icon: 🗓️
---

## Karte: Belegung im Fächermodell
quelle: Stochastik - Kapitel 5 - Kollisionsprobleme.pdf, Folien 107-108

Jedes zufällig einsortierte Element belegt ein Fach. Eine Kollision tritt auf, sobald ein bereits besetztes Fach erneut gewählt wird. Für das Geburtstagsmodell steht je ein Fach für einen der 365 Tage. Der Schalttag und Mehrlingsgeburten bleiben im Modell unberücksichtigt.

## Karte: Keine Kollision in den ersten k Zügen
tag: formel
quelle: Stochastik - Kapitel 5 - Kollisionsprobleme.pdf, Folie 109

\(X_n\) ist der Index der ersten Kollision bei \(n\) Fächern. Solange alle gewählten Fächer verschieden sein sollen, fällt die Zahl freier Fächer pro Zug um eins. \[\mathbb P(X_n\ge k+1)=\frac{n\cdot(n-1)\cdots(n-k+1)}{n^k}\]

## Karte: Mindestens eine oder genau die erste Kollision
quelle: Stochastik - Kapitel 5 - Kollisionsprobleme.pdf, Folien 109-110

Für eine Kollision bis Zug \(k\) wird die kollisionsfreie Wahrscheinlichkeit von 1 abgezogen. Für die erste Kollision <b>genau</b> im \(k\)-ten Zug bleiben die ersten \(k-1\) Fächer verschieden. Im letzten Zug muss eines dieser \(k-1\) Fächer gewählt werden.

## Ablauf: Warum die Anzahl freier Fächer sinkt
nach: Keine Kollision in den ersten k Zügen
quelle: Stochastik - Kapitel 5 - Kollisionsprobleme.pdf, Folien 108-110

```json
{
  "id": "freie-faecher",
  "visual": {
    "kind": "array",
    "label": "Möglichkeiten bei bislang verschiedenen Geburtstagen",
    "values": [
      365,
      364,
      363,
      "…"
    ]
  },
  "steps": [
    {
      "title": "Erster Geburtstag",
      "text": "Jeder der 365 Tage ist frei.",
      "highlights": [
        { "kind": "array-index", "index": 0, "role": "target" }
      ]
    },
    {
      "title": "Zweiter und dritter Geburtstag",
      "text": "Für die zweite Person bleiben 364 Tage ohne Kollision. Waren beide Tage verschieden, bleiben für die dritte 363.",
      "highlights": [
        { "kind": "array-index", "index": 1, "role": "target" },
        { "kind": "array-index", "index": 2, "role": "target" }
      ]
    },
    {
      "title": "Gegenereignis verwenden",
      "text": "Die Faktoren \\(365/365\\), \\(364/365\\), \\(363/365\\) und die weiteren Faktoren ergeben multipliziert die Wahrscheinlichkeit für lauter verschiedene Geburtstage. Das Gegenereignis liefert mindestens eine Kollision.",
      "highlights": [
        { "kind": "array-index", "index": 0, "role": "result" },
        { "kind": "array-index", "index": 1, "role": "result" },
        { "kind": "array-index", "index": 2, "role": "result" },
        { "kind": "array-index", "index": 3, "role": "result" }
      ]
    }
  ]
}
```

## Frage: Welches Gegenereignis hilft bei einer Kollision bis Zug \(k\)?
id: kollision-bis-k
quelle: Stochastik - Kapitel 5 - Kollisionsprobleme.pdf, Folie 109

Die ersten \(k\) Züge belegen verschiedene Fächer. Die erste Kollision liegt frühestens bei Zug \(k+1\).

## Frage: Wie viele Fächer lösen beim \(k\)-ten Zug die erste Kollision aus?
id: genaue-kollision
quelle: Stochastik - Kapitel 5 - Kollisionsprobleme.pdf, Folie 110

Wenn bisher keine Kollision auftrat, sind genau \(k-1\) Fächer belegt.

## Aufgabe: Gemeinsame Geburtstage
id: geburtstagsgruppe
quelle: Stochastik - Kapitel 5 - Kollisionsprobleme.pdf, Folien 108-110

Im Folienmodell mit 365 Fächern betrachten wir 18 Personen. Bestimme die Wahrscheinlichkeit für mindestens einen gemeinsamen Geburtstag und die Wahrscheinlichkeit, dass erst die 18. Person einen bereits gesehenen Geburtstag hat.
