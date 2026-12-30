---
id: neuronale-netze
title: Perzeptron, Backpropagation und Faltungsnetze
icon: 🧠
---

## Karte: Netze als Modelle
quelle: ML05-NeuronaleNetze_OER_final.pdf, Folien 4-8

Ein Netz verknüpft viele Einheiten, deren Aktivierungen von Eingaben und Verbindungsgewichten abhängen. Neuronale Netze werden unter anderem für hochdimensionale Eingaben verwendet. Die Folien unterscheiden biologische Motivation und funktionale Modellierung.

## Karte: Schwellwertelement
quelle: ML05-NeuronaleNetze_OER_final.pdf, Folien 11-14, 23-26

Das Perzeptron berechnet eine gewichtete Summe und vergleicht sie mit einer Schwelle. Ein Bias kann als Gewicht einer konstanten Eingabe \(x_0=1\) dargestellt werden. Geometrisch liegt die Trennfläche dort, wo die gewichtete Summe gerade der Schwelle entspricht.

## Karte: Von einem Element zum mehrschichtigen Netz
quelle: ML05-NeuronaleNetze_OER_final.pdf, Folien 30-33, 51-57

Ein Schwellwertelement trennt nur linear trennbare Fälle. Mehrere Elemente lassen sich zu Teilentscheidungen und einer gemeinsamen Entscheidung verbinden. Mehrschichtige Perzeptronen besitzen Eingabe-, verborgene und Ausgabeschichten.

## Karte: Gradientenabstieg für Gewichte
quelle: ML05-NeuronaleNetze_OER_final.pdf, Folien 35-38, 44-48

Ausgehend von kleinen Startgewichten wird der Fehler über Trainingsbeispiele berechnet. Die Gewichte bewegen sich entgegen dem Gradienten der Fehlerfunktion. Die Lernrate bestimmt die Schrittgröße. Im Batch-Verfahren werden Änderungen gesammelt, im inkrementellen Verfahren pro Beispiel angewendet.

## Karte: Aktivierung und Backpropagation
quelle: ML05-NeuronaleNetze_OER_final.pdf, Folien 58-66

Für differenzierbares Lernen ersetzt die Vorlesung die harte Schwelle durch eine Sigmoidfunktion. Zunächst werden Eingaben vorwärts ausgewertet. Das Fehlersignal wird an den Ausgängen berechnet und über die Gewichte rückwärts an verborgene Einheiten weitergegeben. Danach erfolgt die Gewichtsänderung.

## Karte: Lernrate und frühes Anhalten
quelle: ML05-NeuronaleNetze_OER_final.pdf, Folien 76-81, 87-90

Zu große Lernraten können über günstige Gewichte hinausspringen, kleine Lernraten machen das Lernen langsam. Startgewichte und Netzstruktur beeinflussen das Ergebnis. Der Validierungsfehler hilft beim Abbruch, bevor der weiter fallende Trainingsfehler zu Überanpassung führt.

## Karte: Faltung und Pooling
quelle: ML05-NeuronaleNetze_OER_final.pdf, Folien 104-112

Ein Filter verarbeitet jeweils einen lokalen Ausschnitt mit über das Bild geteilten Gewichten. Die Ausgaben bilden eine Merkmalskarte, die räumliche Positionen erhält. Max Pooling reduziert ihre Größe, indem es lokale Maxima übernimmt.

## Ablauf: Logisches UND als Schwellwertelement
nach: Schwellwertelement
quelle: ML05-NeuronaleNetze_OER_final.pdf, Folien 11-13, 26

```json
{
  "id": "und-perzeptron",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "Ausgabe mit 2x₁ + 2x₂ und Schwelle 3",
        "layout": "table",
        "values": [
          [
            0,
            0,
            0,
            0
          ],
          [
            0,
            1,
            2,
            0
          ],
          [
            1,
            0,
            2,
            0
          ],
          [
            1,
            1,
            4,
            1
          ]
        ],
        "colLabels": [
          "x₁",
          "x₂",
          "Summe",
          "Ausgabe"
        ]
      }
    ]
  },
  "steps": [
    {
      "title": "Eingaben gewichten",
      "text": "Beide Eingaben werden mit 2 gewichtet. Eine einzelne Eins liefert deshalb die Summe 2.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 2, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 2, "role": "target" }
      ]
    },
    {
      "title": "Schwelle vergleichen",
      "text": "Die ersten drei Zeilen bleiben unter der Schwelle 3. Ihre Ausgabe ist 0.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 3, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 3, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 3, "role": "target" }
      ]
    },
    {
      "title": "UND ausgeben",
      "text": "Nur bei zwei Einsen liegt die Summe 4 über der Schwelle. Das Element gibt genau in diesem Fall 1 aus.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 3, "col": 2, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 3, "col": 3, "role": "result" }
      ]
    }
  ]
}
```

## Ablauf: Den Vorwärts- und Rückwärtslauf unterscheiden
nach: Aktivierung und Backpropagation
quelle: ML05-NeuronaleNetze_OER_final.pdf, Folien 55-56, 63-65

```json
{
  "id": "backprop-vor-zurueck",
  "visual": {
    "kind": "graph",
    "directed": true,
    "nodes": [
      { "id": "i", "label": "x", "x": 14, "y": 22, "note": "Eingabe" },
      { "id": "h", "label": "h", "x": 50, "y": 22, "note": "verborgen" },
      { "id": "o", "label": "o", "x": 86, "y": 22, "note": "Ausgabe" },
      { "id": "t", "label": "t", "x": 86, "y": 47, "note": "Zielwert" }
    ],
    "edges": [
      { "to": "h", "from": "i" },
      { "to": "o", "from": "h" },
      { "to": "o", "from": "t" },
      { "to": "h", "from": "o" }
    ]
  },
  "steps": [
    {
      "title": "Vorwärts auswerten",
      "text": "Die Eingabe wird durch verborgene Einheiten zur Ausgabeschicht weitergegeben.",
      "highlights": [
        { "kind": "graph-edge", "from": "i", "to": "h", "role": "active" },
        { "kind": "graph-edge", "from": "h", "to": "o", "role": "active" }
      ]
    },
    {
      "title": "Fehlersignal am Ausgang berechnen",
      "text": "Der Zielwert und der vorhergesagte Wert bestimmen das Fehlersignal der Ausgabeeinheit.",
      "highlights": [
        { "kind": "graph-edge", "from": "t", "to": "o", "role": "active" },
        { "kind": "graph-node", "node": "o", "role": "active" }
      ]
    },
    {
      "title": "Signal rückwärts weitergeben",
      "text": "Die Ausgangssignale bestimmen über die Gewichte die Signale der verborgenen Einheiten. Diese Größen steuern danach die Aktualisierung der Gewichte.",
      "highlights": [
        { "kind": "graph-edge", "from": "o", "to": "h", "role": "active" },
        { "kind": "graph-node", "node": "h", "role": "target" }
      ]
    }
  ]
}
```

## Frage: Wie entscheidet ein Schwellwertelement über seine Klasse?
id: perzeptron-entscheidung
quelle: ML05-NeuronaleNetze_OER_final.pdf, Folien 11-14

Es vergleicht die gewichtete Summe mit der Schwelle.

## Frage: Warum reichen mehrere Schichten weiter als ein Schwellwertelement?
id: linear-trennbar
quelle: ML05-NeuronaleNetze_OER_final.pdf, Folien 32-33, 51-57

Mehrere Einheiten können getrennte Teilentscheidungen kombinieren. Ein einzelnes Schwellwertelement zieht nur eine lineare Trennfläche.

## Frage: In welcher Richtung laufen Vorhersage und Fehlerweitergabe?
id: backprop-schritte
quelle: ML05-NeuronaleNetze_OER_final.pdf, Folien 64-66

Die Vorhersage läuft von der Eingabe zum Ausgang. Fehlersignale laufen von der Ausgabeschicht zu vorgelagerten Schichten.

## Frage: Welche Messung kann einen geeigneten Abbruchzeitpunkt anzeigen?
id: validierung-abbruch
quelle: ML05-NeuronaleNetze_OER_final.pdf, Folien 87-90

Der Fehler auf getrennten Validierungsdaten, besonders wenn er steigt und der Trainingsfehler sinkt.

## Aufgabe: Ein Schwellwertelement prüfen
id: schwellenwerte-testen
quelle: ML05-NeuronaleNetze_OER_final.pdf, Folien 11-14, 26

Ein Element hat die Gewichte \(w_1=3\) und \(w_2=1\) sowie die Schwelle 2,5. Welche Klasse gibt es für die vier binären Eingabepaare aus? Stelle gewichtete Summe und Klasse tabellarisch zusammen.
