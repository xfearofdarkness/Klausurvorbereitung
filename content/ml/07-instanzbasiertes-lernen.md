---
id: instanzbasiertes-lernen
title: k-nächste Nachbarn und Distanzmaße
icon: 📍
---

## Karte: Lazy Learning und Mehrheitswahl
quelle: ML07-InstanzbasiertesLernen_OER_final.pdf, Folien 3-7, 24

Beim instanzbasierten Lernen werden Trainingsbeispiele aufbewahrt. Erst für eine Anfrage werden die \(k\) nächstgelegenen Beispiele bestimmt. Für die Klassifikation entscheidet die häufigste Klasse unter ihnen. Die Wahl von \(k\) kann das Ergebnis ändern.

## Karte: Stimmen nach Nähe gewichten
quelle: ML07-InstanzbasiertesLernen_OER_final.pdf, Folien 8-9

Ein gewichtetes Verfahren gibt näheren Nachbarn einen größeren Einfluss. Die Folien verwenden Gewichte über den inversen quadratischen Abstand. Für reelle Zielwerte werden die Werte der Nachbarn als gewichtetes Mittel zusammengefasst. Die Shepard-Methode dehnt die Gewichtung auf alle Trainingsbeispiele aus. Das erhöht den Aufwand bei der Vorhersage.

## Karte: Minkowski-Distanzen
quelle: ML07-InstanzbasiertesLernen_OER_final.pdf, Folien 10-13

Manhattan-Abstand summiert absolute Attributdifferenzen. Euklidischer Abstand zieht die Quadratwurzel aus der Summe quadrierter Differenzen. Die Maximum-Distanz verwendet die größte Attributdifferenz.

## Karte: Skalen und Merkmalsgewichte
quelle: ML07-InstanzbasiertesLernen_OER_final.pdf, Folien 14-16, 20

Breitere Wertebereiche können den Abstand dominieren. Skalierung und Attributgewichte beeinflussen, welche Merkmale für die Nachbarschaft zählen. Viele irrelevante Dimensionen können sinnvolle Nachbarn verdecken.

## Karte: Lokale Vorhersage und Aufwand
quelle: ML07-InstanzbasiertesLernen_OER_final.pdf, Folien 7, 21-24

Lazy Learning generalisiert erst zur Anfragezeit und ist beim Trainieren günstig. Bei der Vorhersage fallen Suchen und Distanzrechnungen an. Eager Learning baut das Modell vorher auf. Bei 1-NN entspricht jede Region des Datenraums dem Bereich ihres nächsten Trainingspunkts.

## Ablauf: Wie k die vorhergesagte Klasse ändert
nach: Lazy Learning und Mehrheitswahl
quelle: ML07-InstanzbasiertesLernen_OER_final.pdf, Folien 5-6

```json
{
  "id": "knn-stimmen",
  "visual": {
    "kind": "graph",
    "directed": false,
    "nodes": [
      { "id": "q", "label": "?", "x": 58, "y": 17, "note": "Anfrage" },
      { "id": "p", "label": "+", "x": 55, "y": 38 },
      { "id": "n1", "label": "−", "x": 25, "y": 20 },
      { "id": "n2", "label": "−", "x": 39, "y": 57 }
    ],
    "edges": [
      { "to": "p", "from": "q" },
      { "to": "n1", "from": "q" },
      { "to": "n2", "from": "q" }
    ]
  },
  "steps": [
    {
      "title": "Nächsten Nachbarn suchen",
      "text": "Der Ausschnitt zeigt die Anfrage und die drei nächsten Punkte aus der Abbildung. Der nächste Punkt trägt ein Plus.",
      "highlights": [
        { "kind": "graph-edge", "from": "q", "to": "p", "role": "active" },
        { "kind": "graph-node", "node": "p", "role": "active" }
      ]
    },
    {
      "title": "Mit k = 1 entscheiden",
      "text": "Eine Stimme genügt. Die Vorhersage ist in diesem Fall positiv.",
      "highlights": [
        { "kind": "graph-node", "node": "p", "role": "target" }
      ]
    },
    {
      "title": "Mit k = 3 neu abstimmen",
      "text": "Zu der positiven Stimme kommen zwei negative hinzu. Mit drei Nachbarn ist die Vorhersage deshalb negativ.",
      "highlights": [
        { "kind": "graph-edge", "from": "q", "to": "p", "role": "active" },
        { "kind": "graph-edge", "from": "q", "to": "n1", "role": "active" },
        { "kind": "graph-edge", "from": "q", "to": "n2", "role": "active" },
        { "kind": "graph-node", "node": "n1", "role": "target" },
        { "kind": "graph-node", "node": "n2", "role": "target" }
      ]
    }
  ]
}
```

## Frage: Wie kommt kNN für eine neue Instanz zur Klasse?
id: mehrheitswahl
quelle: ML07-InstanzbasiertesLernen_OER_final.pdf, Folien 5-6

Es sucht die k nächsten Trainingspunkte und bestimmt die Mehrheitsklasse in dieser Nachbarschaft.

## Frage: Was unterscheiden Manhattan-, euklidischer und Maximum-Abstand?
id: distanzarten
quelle: ML07-InstanzbasiertesLernen_OER_final.pdf, Folie 12

Summe der absoluten Differenzen, Wurzel der Summe quadrierter Differenzen und größte absolute Differenz.

## Frage: Warum ist Skalierung für kNN wichtig?
id: skalierung-knn
quelle: ML07-InstanzbasiertesLernen_OER_final.pdf, Folien 14, 16

Merkmale mit großem Wertebereich können die Distanz dominieren und dadurch die Auswahl der Nachbarn bestimmen.

## Aufgabe: Vorhersagen für 1-NN und 3-NN
id: nachbarn-auswaehlen
quelle: ML07-InstanzbasiertesLernen_OER_final.pdf, Folien 5-6, 12

Anfragepunkt ist (0,0). Die Trainingspunkte sind (1,0) der Klasse A, (0,2) und (3,0) der Klasse B sowie (0,4) der Klasse A. Berechne die euklidischen Abstände und ermittle beide Vorhersagen.
