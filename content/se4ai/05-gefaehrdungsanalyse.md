---
id: gefaehrdungsanalyse
title: STPA und Fehlerbaumanalyse
icon: 🌳
---

## Karte: Mit möglichen Verlusten beginnen
quelle: 04_05_mistakes.pdf, Folien 69-78

Gefährdungsanalyse sammelt mögliche Schäden früh und priorisiert sie nach Auswirkung und Wahrscheinlichkeit. Die verwendeten STPA-Einstiegsschritte erfassen direkte und indirekte Stakeholder, ihre Ziele, mögliche Verluste und Anforderungen zur Vermeidung.

## Karte: Fehlerbaum lesen
quelle: 04_05_mistakes.pdf, Folien 81-84

Das Top-Ereignis beschreibt die Verletzung einer Anforderung. Zwischenereignisse werden durch weitere Ereignisse erklärt. Basisereignisse beenden den betrachteten Zweig. Ein ODER-Gatter genügt bei einem Teilereignis, ein UND-Gatter verlangt alle.

## Karte: Minimale Schnittmengen und Gegenmaßnahmen
quelle: 04_05_mistakes.pdf, Folien 84, 90, 93

Eine minimale Schnittmenge enthält eine gerade ausreichende Kombination von Basisereignissen für das Top-Ereignis. Beim Entwurf kann man eine Ursache aus dem Fehlerbaum entfernen oder eine einzelne Ursache erst in Kombination mit weiteren Ereignissen zum Fehler werden lassen.

## Karte: Analyse wiederholen
quelle: 04_05_mistakes.pdf, Folien 84, 94, 97-99

Detaillierung und Abdeckung hängen vom Wissen über System und Umgebung ab. Die Analyse wird nach Entwurfsänderungen wiederholt. Gespräche mit Fachleuten können bisher übersehene Ursachen sichtbar machen.

## Ablauf: UND und ODER im Fehlerbaum unterscheiden
nach: Fehlerbaum lesen
quelle: 04_05_mistakes.pdf, Folien 81-84

```json
{
  "id": "raum-ohne-licht",
  "visual": {
    "kind": "graph",
    "directed": true,
    "nodes": [
      { "id": "t", "label": "L", "x": 50, "y": 5, "note": "kein Licht" },
      { "id": "b", "label": "UND", "x": 15, "y": 30, "note": "beide Lampen" },
      { "id": "s", "label": "S", "x": 50, "y": 30, "note": "Schalter defekt" },
      { "id": "v", "label": "V", "x": 85, "y": 30, "note": "keine Spannung" },
      { "id": "b1", "label": "1", "x": 7, "y": 55 },
      { "id": "b2", "label": "2", "x": 27, "y": 55 }
    ],
    "edges": [
      { "to": "b", "from": "t" },
      { "to": "s", "from": "t" },
      { "to": "v", "from": "t" },
      { "to": "b1", "from": "b" },
      { "to": "b2", "from": "b" }
    ]
  },
  "steps": [
    {
      "title": "Vom Top-Ereignis ausgehen",
      "text": "Der Raum bleibt dunkel, wenn beide Lampen defekt sind, der Schalter ausfällt oder keine Spannung anliegt. Die drei Zweige sind über ODER verbunden.",
      "highlights": [
        { "kind": "graph-edge", "from": "t", "to": "b", "role": "active" },
        { "kind": "graph-edge", "from": "t", "to": "s", "role": "active" },
        { "kind": "graph-edge", "from": "t", "to": "v", "role": "active" }
      ]
    },
    {
      "title": "Beide Lampen am UND-Gatter prüfen",
      "text": "Ein einzelner Lampendefekt genügt in diesem Zweig nicht. Beide Lampen müssen ausgefallen sein.",
      "highlights": [
        { "kind": "graph-edge", "from": "b", "to": "b1", "role": "active" },
        { "kind": "graph-edge", "from": "b", "to": "b2", "role": "active" },
        { "kind": "graph-node", "node": "b1", "role": "active" },
        { "kind": "graph-node", "node": "b2", "role": "active" }
      ]
    },
    {
      "title": "Minimale Kombinationen ablesen",
      "text": "Der Schalterdefekt allein ist bereits ein ausreichender Fall. Für den Lampenzweig bilden die beiden Defekte zusammen eine minimale Schnittmenge. Der Spannungszweig lässt sich weiter verfeinern.",
      "highlights": [
        { "kind": "graph-node", "node": "s", "role": "target" },
        { "kind": "graph-node", "node": "b1", "role": "target" },
        { "kind": "graph-node", "node": "b2", "role": "target" }
      ]
    }
  ]
}
```

## Frage: Welche Schritte verwendet die Vorlesung zur anfänglichen Identifikation von Gefahren mit STPA?
id: stpa-reihenfolge
quelle: 04_05_mistakes.pdf, Folien 72-74

Stakeholder erfassen, ihre Ziele verstehen, mögliche Verluste benennen und Anforderungen zu ihrer Vermeidung entwickeln.

## Frage: Wann tritt das Elternereignis bei UND bzw. ODER ein?
id: fehlerbaum-gatter
quelle: 04_05_mistakes.pdf, Folien 82-84

Bei UND müssen alle Teilereignisse eintreten, bei ODER reicht eines.

## Frage: Was bedeutet minimal bei einer Schnittmenge im Fehlerbaum?
id: schnittmenge-minimal
quelle: 04_05_mistakes.pdf, Folie 84

Jede darin enthaltene Ursache wird für genau diese Kombination benötigt, damit sie das Top-Ereignis auslöst.

## Aufgabe: Einen Fehlerbaum auswerten
id: fehlerbaum-lampe
quelle: 04_05_mistakes.pdf, Folien 81-84

Eine Anzeige fällt aus, wenn die Stromversorgung fehlt oder beide redundanten Anzeigemodule defekt sind. Stelle den Fehlerbaum mit UND- und ODER-Gattern dar und bestimme alle minimalen Schnittmengen.
