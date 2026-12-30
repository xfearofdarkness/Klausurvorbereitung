---
id: mehrstufige-prozesse
title: Baumdiagramme und Pfadregeln
icon: 🌳
---

## Karte: Vom Teilexperiment zum Tupel
quelle: Stochastik - Kapitel 7 - Mehrstufige stochastische Prozesse.pdf, Folien 160, 167

Ein Ergebnis einer Folge aus \(n\) Teilexperimenten ist ein \(n\)-Tupel. Die Startverteilung gibt den ersten Schritt vor. Jede Übergangswahrscheinlichkeit beschreibt den nächsten Schritt unter den Voraussetzungen des bisherigen Pfades.

## Karte: Pólya-Urne
quelle: Stochastik - Kapitel 7 - Mehrstufige stochastische Prozesse.pdf, Folien 161-162

Zu Beginn liegen eine rote und drei schwarze Kugeln in der Urne. Nach der ersten Ziehung wird die Kugel zusammen mit einer weiteren derselben Farbe zurückgelegt. Deshalb hängen die Chancen der zweiten Ziehung von der ersten Farbe ab.

## Karte: Erste Pfadregel
quelle: Stochastik - Kapitel 7 - Mehrstufige stochastische Prozesse.pdf, Folien 163, 165, 167

Auf einem Pfad werden Start- und Übergangswahrscheinlichkeiten multipliziert. Für zwei Stufen erhält man \(p(\omega_1,\omega_2)=p_1(\omega_1)\cdot p_2(\omega_2\mid\omega_1)\). Die Übergänge aus einem Knoten summieren sich zu 1.

## Karte: Zweite Pfadregel
quelle: Stochastik - Kapitel 7 - Mehrstufige stochastische Prozesse.pdf, Folien 164, 166

Für ein Ereignis mit mehreren passenden Blattknoten werden die Wahrscheinlichkeiten dieser Pfade addiert. Im Urnenbeispiel zählt für „zweite Kugel rot“ sowohl der Pfad Rot–Rot als auch Schwarz–Rot.

## Ablauf: Zweite rote Kugel in der Pólya-Urne
nach: Zweite Pfadregel
quelle: Stochastik - Kapitel 7 - Mehrstufige stochastische Prozesse.pdf, Folien 161-164

```json
{
  "id": "polya-pfade",
  "visual": {
    "kind": "graph",
    "directed": true,
    "nodes": [
      { "id": "root", "label": "Urne", "x": 50, "y": 5 },
      { "id": "r", "label": "r", "x": 25, "y": 27 },
      { "id": "s", "label": "s", "x": 75, "y": 27 },
      { "id": "rr", "label": "rr", "x": 9, "y": 52 },
      { "id": "rs", "label": "rs", "x": 35, "y": 52 },
      { "id": "sr", "label": "sr", "x": 65, "y": 52 },
      { "id": "ss", "label": "ss", "x": 91, "y": 52 }
    ],
    "edges": [
      { "to": "r", "label": "1/4", "from": "root" },
      { "to": "s", "label": "3/4", "from": "root" },
      { "to": "rr", "label": "2/5", "from": "r" },
      { "to": "rs", "label": "3/5", "from": "r" },
      { "to": "sr", "label": "1/5", "from": "s" },
      { "to": "ss", "label": "4/5", "from": "s" }
    ]
  },
  "steps": [
    {
      "title": "Erste Farbe ziehen",
      "text": "Eine von vier Kugeln ist rot. Die erste Farbe bestimmt, welche weitere Kugel zur Urne kommt.",
      "highlights": [
        { "kind": "graph-edge", "from": "root", "to": "r", "role": "active" },
        { "kind": "graph-edge", "from": "root", "to": "s", "role": "active" }
      ]
    },
    {
      "title": "Passende Pfade multiplizieren",
      "text": "Für Rot–Rot ergibt sich \\(\\frac14\\cdot\\frac25=\\frac2{20}\\), für Schwarz–Rot \\(\\frac34\\cdot\\frac15=\\frac3{20}\\).",
      "highlights": [
        { "kind": "graph-edge", "from": "r", "to": "rr", "role": "active" },
        { "kind": "graph-edge", "from": "s", "to": "sr", "role": "active" }
      ]
    },
    {
      "title": "Passende Blätter addieren",
      "text": "Die zweite Kugel ist rot mit Wahrscheinlichkeit \\(\\frac2{20}+\\frac3{20}=\\frac14\\).",
      "highlights": [
        { "kind": "graph-node", "node": "rr", "role": "target" },
        { "kind": "graph-node", "node": "sr", "role": "target" }
      ]
    }
  ]
}
```

## Frage: Was wird entlang eines Pfades multipliziert?
id: produktregel
quelle: Stochastik - Kapitel 7 - Mehrstufige stochastische Prozesse.pdf, Folien 163, 165

Die Startwahrscheinlichkeit und die Übergangswahrscheinlichkeiten der aufeinanderfolgenden Schritte.

## Frage: Was addiert man bei der zweiten Pfadregel?
id: summenregel
quelle: Stochastik - Kapitel 7 - Mehrstufige stochastische Prozesse.pdf, Folien 164, 166

Die Wahrscheinlichkeiten der disjunkten Pfade, deren Blätter zum gesuchten Ereignis gehören.

## Aufgabe: Ziehen mit Verstärkung
id: polya-variation
quelle: Stochastik - Kapitel 7 - Mehrstufige stochastische Prozesse.pdf, Folien 161-166

Eine Urne enthält anfangs zwei rote und drei schwarze Kugeln. Nach der ersten Ziehung legst du die gezogene Kugel mit einer zusätzlichen Kugel derselben Farbe zurück. Skizziere den Baum und bestimme die Wahrscheinlichkeit dafür, dass die zweite Kugel schwarz ist.
