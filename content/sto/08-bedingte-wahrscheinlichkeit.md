---
id: bedingte-wahrscheinlichkeit
title: Bedingte Wahrscheinlichkeit und Bayes
icon: 🔀
---

## Karte: Bedingte Wahrscheinlichkeit
tag: formel
quelle: Stochastik - Kapitel 8 - Bedingte Wahrscheinlichkeiten.pdf, Folie 171

Für \(\mathbb P(B)>0\) gilt \(\mathbb P(A\mid B)=\frac{\mathbb P(A\cap B)}{\mathbb P(B)}\). Daraus ergibt sich \(\mathbb P(B)\cdot\mathbb P(A\mid B)=\mathbb P(A\cap B)\).

## Karte: Multiplikationsregel
quelle: Stochastik - Kapitel 8 - Bedingte Wahrscheinlichkeiten.pdf, Folie 173

Die Wahrscheinlichkeit eines Pfades ist das Produkt aus der Wahrscheinlichkeit des ersten Ereignisses und den bedingten Wahrscheinlichkeiten der weiteren Ereignisse. Jede Bedingung umfasst alle vorangegangenen Ereignisse des Pfades. Die Regel setzt voraus, dass die verwendeten bedingten Wahrscheinlichkeiten definiert sind.

## Karte: Totale Wahrscheinlichkeit
tag: formel
quelle: Stochastik - Kapitel 8 - Bedingte Wahrscheinlichkeiten.pdf, Folie 174

Die paarweise disjunkten Ereignisse \(A_j\) bilden zusammen \(\Omega\). Dann gilt \[\mathbb P(B)=\sum_{j=1}^{\infty}\mathbb P(A_j)\cdot\mathbb P(B\mid A_j).\] Ein Zweig mit \(\mathbb P(A_j)=0\) trägt den Summanden 0 bei.

## Karte: Satz von Bayes
quelle: Stochastik - Kapitel 8 - Bedingte Wahrscheinlichkeiten.pdf, Folie 176

Für dieselbe Zerlegung und \(\mathbb P(B)>0\) gilt \[\mathbb P(A_k\mid B)=\frac{\mathbb P(A_k)\cdot\mathbb P(B\mid A_k)}{\mathbb P(B)}.\] Die Wahrscheinlichkeit von \(A_k\) vor der Beobachtung heißt a priori, die bedingte Wahrscheinlichkeit nach Beobachtung von \(B\) a posteriori.

## Karte: Beispiel mit Wettervorhersage
tag: beispiel
quelle: Stochastik - Kapitel 8 - Bedingte Wahrscheinlichkeiten.pdf, Folien 180-182

Die Vorhersage lautet mit Wahrscheinlichkeit \(0{,}6\) „schön“ und sonst „schlecht“. Die jeweilige Trefferquote beträgt \(0{,}8\) bzw. \(0{,}9\). Schönes Wetter hat damit Wahrscheinlichkeit \(0{,}8\cdot0{,}6+(1-0{,}9)\cdot0{,}4=0{,}52\). Bei schönem Wetter war die gute Vorhersage mit Wahrscheinlichkeit \(\frac{0{,}8\cdot0{,}6}{0{,}52}\approx0{,}92\) richtig.

## Ablauf: Vom Wetterbericht zur Bayes-Wahrscheinlichkeit
nach: Beispiel mit Wettervorhersage
quelle: Stochastik - Kapitel 8 - Bedingte Wahrscheinlichkeiten.pdf, Folien 180-182

```json
{
  "id": "wetter-pfade",
  "intro": "Aₛ steht für schön gemeldetes Wetter, Aₙ für schlecht gemeldetes Wetter. B bedeutet, dass es tatsächlich schön ist.",
  "visual": {
    "kind": "graph",
    "directed": true,
    "nodes": [
      { "id": "root", "label": "Start", "x": 50, "y": 5 },
      { "id": "gut", "label": "Aₛ", "x": 25, "y": 27 },
      { "id": "schlecht", "label": "Aₙ", "x": 75, "y": 27 },
      { "id": "gg", "label": "B", "x": 8, "y": 53 },
      { "id": "gn", "label": "Bᶜ", "x": 34, "y": 53 },
      { "id": "ng", "label": "B", "x": 66, "y": 53 },
      { "id": "nn", "label": "Bᶜ", "x": 92, "y": 53 }
    ],
    "edges": [
      { "to": "gut", "label": "0,6", "from": "root" },
      { "to": "schlecht", "label": "0,4", "from": "root" },
      { "to": "gg", "label": "0,8", "from": "gut" },
      { "to": "gn", "label": "0,2", "from": "gut" },
      { "to": "ng", "label": "0,1", "from": "schlecht" },
      { "to": "nn", "label": "0,9", "from": "schlecht" }
    ]
  },
  "steps": [
    {
      "title": "Zuerst die Vorhersage",
      "text": "In 60 % der Fälle wird schönes Wetter vorhergesagt, in 40 % schlechtes Wetter.",
      "highlights": [
        { "kind": "graph-edge", "from": "root", "to": "gut", "role": "active" },
        { "kind": "graph-edge", "from": "root", "to": "schlecht", "role": "active" }
      ]
    },
    {
      "title": "Beide Wege zu schönem Wetter",
      "text": "\\(B\\) bedeutet schönes Wetter. Addiere die beiden Pfade zu \\(B\\): \\(0{,}6\\cdot0{,}8+0{,}4\\cdot0{,}1=0{,}52\\).",
      "highlights": [
        { "kind": "graph-edge", "from": "root", "to": "gut", "role": "active" },
        { "kind": "graph-edge", "from": "root", "to": "schlecht", "role": "active" },
        { "kind": "graph-edge", "from": "gut", "to": "gg", "role": "active" },
        { "kind": "graph-edge", "from": "schlecht", "to": "ng", "role": "active" }
      ]
    },
    {
      "title": "Blickrichtung umkehren",
      "text": "Von den Fällen mit schönem Wetter stammen \\(\\frac{0{,}8\\cdot0{,}6}{0{,}52}\\approx0{,}92\\) aus dem Pfad, auf dem schönes Wetter vorhergesagt wurde.",
      "highlights": [
        { "kind": "graph-node", "node": "gg", "role": "target" },
        { "kind": "graph-edge", "from": "root", "to": "gut", "role": "active" },
        { "kind": "graph-edge", "from": "gut", "to": "gg", "role": "active" }
      ]
    }
  ]
}
```

## Karte: Drei-Türen-Problem
quelle: Stochastik - Kapitel 8 - Bedingte Wahrscheinlichkeiten.pdf, Folien 178-179

Du wählst Tür 1. Der Moderator kennt die Lage des Autos, öffnet eine andere Tür mit einer Niete und wählt bei zwei Möglichkeiten gleichwahrscheinlich. Nachdem er Tür 3 geöffnet hat, liefert Bayes \(\mathbb P(A_2\mid M_3)=2/3\) für das Auto hinter Tür 2.

## Ablauf: Warum ein Türwechsel die Chance erhöht
nach: Drei-Türen-Problem
quelle: Stochastik - Kapitel 8 - Bedingte Wahrscheinlichkeiten.pdf, Folien 178-179

```json
{
  "id": "drei-tueren-bayes",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "Moderator öffnet Tür 3",
        "layout": "table",
        "values": [
          [
            "1/3",
            "1/2",
            "1/6"
          ],
          [
            "1/3",
            "1",
            "1/3"
          ],
          [
            "1/3",
            "0",
            "0"
          ]
        ],
        "rowLabels": [
          "Auto hinter 1",
          "Auto hinter 2",
          "Auto hinter 3"
        ],
        "colLabels": [
          "Prior",
          "Tür 3 geöffnet",
          "gemeinsam"
        ]
      }
    ]
  },
  "steps": [
    {
      "title": "Moderatorregel anwenden",
      "text": "Bei einem Auto hinter Tür 1 kann der Moderator zwei Ziegen zeigen. In den beiden anderen Fällen hat er nur eine Wahl.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 1, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 1, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 1, "role": "target" }
      ]
    },
    {
      "title": "Beobachtung gewichten",
      "text": "Tür 3 wird insgesamt mit Wahrscheinlichkeit \\(1/6+1/3=1/2\\) geöffnet.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 2, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 2, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 2, "role": "target" }
      ]
    },
    {
      "title": "Posterior für Tür 2 bestimmen",
      "text": "\\((1/3)/(1/2)=2/3\\). Unter der beobachteten Moderatoraktion ist Tür 2 wahrscheinlicher als Tür 1.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 2, "role": "result" }
      ]
    }
  ]
}
```

## Frage: Wie ist \(\mathbb P(A\mid B)\) definiert?
id: bedingte-definition
quelle: Stochastik - Kapitel 8 - Bedingte Wahrscheinlichkeiten.pdf, Folie 171

Für \(\mathbb P(B)>0\) ist es der Quotient \(\frac{\mathbb P(A\cap B)}{\mathbb P(B)}\).

## Frage: Welche Faktoren werden für die Wahrscheinlichkeit eines Pfades multipliziert?
id: pfadprodukt
quelle: Stochastik - Kapitel 8 - Bedingte Wahrscheinlichkeiten.pdf, Folie 173

Die Wahrscheinlichkeit des ersten Ereignisses und für jedes weitere dessen Wahrscheinlichkeit bedingt auf alle vorherigen Ereignisse des Pfades.

## Frage: Wie berechnet man \(\mathbb P(B)\) aus einer disjunkten Zerlegung des Grundraums?
id: totale-wahrscheinlichkeit
quelle: Stochastik - Kapitel 8 - Bedingte Wahrscheinlichkeiten.pdf, Folie 174

Durch Summieren von \(\mathbb P(A_j)\cdot\mathbb P(B\mid A_j)\) über alle Teile. Ein Teil mit Wahrscheinlichkeit 0 trägt 0 bei.

## Frage: Wie erhält man \(\mathbb P(A_k\mid B)\) mit dem Satz von Bayes?
id: bayes
quelle: Stochastik - Kapitel 8 - Bedingte Wahrscheinlichkeiten.pdf, Folie 176

Man dividiert \(\mathbb P(A_k)\cdot\mathbb P(B\mid A_k)\) durch \(\mathbb P(B)>0\).

## Aufgabe: Produktion und Bruchware
id: bruchware-zuordnen
quelle: Stochastik - Übungsserie 05 - Aufgaben.pdf, Aufgabe 5.4

Drei Bäckereien liefern 20 %, 30 % und 50 % aller Packungen. Von den Packungen der einzelnen Bäckereien enthalten 5 %, 8 % bzw. 12 % Bruchware. Wie wahrscheinlich ist Bruchware in einer zufällig gewählten Packung? Wie wahrscheinlich stammt eine Packung mit Bruchware von der dritten Bäckerei?
