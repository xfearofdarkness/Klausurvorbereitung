---
id: kmeans-cmeans
title: k-Means und Fuzzy c-Means
icon: 🎯
---

## Karte: Zentren als Clusterprototypen
quelle: ML10-K_C_Means_OER_final.pdf, Folien 2-5

k-Means repräsentiert jede Gruppe durch einen Mittelpunkt. Ziel ist eine kleine Summe quadrierter Abstände der Instanzen zu ihrem jeweiligen Clusterzentrum. In einer Iteration werden zunächst Punkte zugeordnet und dann die Zentren als Mittelwerte neu berechnet.

## Karte: Zuordnen und neu berechnen
quelle: ML10-K_C_Means_OER_final.pdf, Folien 6-10

Bei festen Zentren entscheidet der jeweils kleinere Abstand. Bei fester Zuordnung beschreibt der Mittelwert die neue Lage des Zentrums. In der Vorlesung endet das Verfahren, wenn sich die Zuordnung nicht mehr ändert.

## Karte: Startwerte und Clusterzahl
quelle: ML10-K_C_Means_OER_final.pdf, Folien 10-13, 17-18

Initialisierung und Zahl der Zentren beeinflussen das Resultat. Mehrere Startwerte erlauben einen Vergleich gefundener Lösungen. k-Means kann in einem lokalen Minimum landen.

## Karte: Fuzzy c-Means und Zugehörigkeiten
quelle: ML10-K_C_Means_OER_final.pdf, Folien 20-22

Statt einer exklusiven Zuordnung bekommt jeder Punkt Zugehörigkeitsgrade zu den Clustern. Diese liegen zwischen 0 und 1 und summieren sich pro Punkt zu 1. Die Zielfunktion gewichtet quadrierte Abstände mit potenzierten Zugehörigkeiten.

## Karte: Iteration und Fuzzifier
quelle: ML10-K_C_Means_OER_final.pdf, Folien 22-24

Die Iteration aktualisiert die Zugehörigkeiten anhand der relativen Abstände, dann die Zentren als gewichtete Mittelwerte. Der Fuzzifier \(m\) steuert, wie scharf die Zugehörigkeiten auf ein Cluster konzentriert sind.

## Ablauf: Zentren aus vier Punkten neu berechnen
nach: Zuordnen und neu berechnen
quelle: ML10-K_C_Means_OER_final.pdf, Folien 5-9

```json
{
  "id": "zentren-aktualisieren",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "Zuordnung im Beispiel mit zwei Clustern",
        "layout": "table",
        "values": [
          [
            "(1, 2)",
            "2",
            "√5",
            "c₁"
          ],
          [
            "(2, 1)",
            "√2",
            "√5",
            "c₁"
          ],
          [
            "(3, 5)",
            "3",
            "2",
            "c₂"
          ],
          [
            "(5, 3)",
            "√5",
            "2",
            "c₂"
          ]
        ],
        "colLabels": [
          "Punkt",
          "zu c₁",
          "zu c₂",
          "Gruppe"
        ]
      }
    ]
  },
  "steps": [
    {
      "title": "Startzentren vergleichen",
      "text": "Für \\((1,2)\\) beträgt der Abstand zu \\((3,2)\\) genau 2. Zu \\((3,3)\\) beträgt er \\(\\sqrt5\\). Die kleinere Distanz weist den Punkt zu \\(c_1\\).",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 1, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 2, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 3, "role": "target" }
      ]
    },
    {
      "title": "Alle Punkte zuordnen",
      "text": "Die ersten zwei Punkte gehen in die erste Gruppe und die letzten zwei in die zweite.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 3, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 3, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 3, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 3, "col": 3, "role": "target" }
      ]
    },
    {
      "title": "Zentren je Gruppe neu mitteln",
      "text": "Die neuen Zentren sind \\((1{,}5;1{,}5)\\) und \\((4;4)\\). Diese Werte bilden die Grundlage für die nächste Zuordnung.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 0, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 0, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 0, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 3, "col": 0, "role": "result" }
      ]
    }
  ]
}
```

## Frage: Welche beiden Schritte wiederholt k-Means?
id: kmeans-iteration
quelle: ML10-K_C_Means_OER_final.pdf, Folie 5

Punkte dem nächsten Zentrum zuordnen und je Gruppe den Mittelwert als neues Zentrum berechnen.

## Frage: Warum lohnt sich k-Means mit mehreren Initialisierungen?
id: kmeans-neustarts
quelle: ML10-K_C_Means_OER_final.pdf, Folien 17-18

Unterschiedliche Startzentren können zu verschiedenen lokalen Minima führen.

## Frage: Welche Normierung gilt für c-Means-Zugehörigkeiten?
id: fuzzy-werte
quelle: ML10-K_C_Means_OER_final.pdf, Folien 21-23

Pro Punkt liegen die Grade zwischen 0 und 1 und summieren sich zu 1.

## Aufgabe: Eine k-Means-Iteration rechnen
id: kmeans-iteration-rechnen
quelle: ML10-K_C_Means_OER_final.pdf, Folien 5-9

Auf einer Zahlengeraden liegen die Punkte 0, 2, 7 und 9. Starte mit Zentren 2 und 7. Ordne die Punkte zu und berechne die neuen Zentren.
