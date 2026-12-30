---
id: modelltests
title: Modelltests, Slices und Invarianten
icon: 🧪
---

## Karte: Wichtige Eingaben auswählen
quelle: 07_model_testing.pdf, Folien 6-17

Grenzwerte und Äquivalenzklassen strukturieren klassische Tests. Für Modelltests sollen Testdaten die Nutzung abbilden. Häufige Fälle, seltene Fehlerfälle und Gruppen mit größeren Folgen brauchen eigene Aufmerksamkeit.

## Karte: Slices für gezielte Auswertung
quelle: 07_model_testing.pdf, Folien 16-20

Ein Slice ist eine Teilmenge anhand relevanter Eigenschaften der Eingaben. Die Modellgüte wird pro Gruppe ausgewertet. Das kann Schwächen zeigen, die der über alle Beispiele gemittelte Wert verdeckt.

## Karte: Fähigkeiten prüfen
quelle: 07_model_testing.pdf, Folien 22-30

Capability-Tests formulieren eine erwartete Teilfähigkeit des Modells und prüfen sie gezielt. Beispiele kann man aus Fachregeln erzeugen, aus vorhandenen Beispielen ableiten oder aus einem Testbestand auswählen. Ein Testbestand kann absichtlich über typische Trainingsfälle hinausgehen.

## Karte: Metamorphe Tests und das Orakelproblem
quelle: 07_model_testing.pdf, Folien 32-37, 40-45

Für eine neue Eingabe ist die korrekte Einzelausgabe oft unbekannt. Metamorphe Tests geben vor, wie sich Ausgaben zweier verwandter Eingaben zueinander verhalten sollen. Eine Invariante fordert, dass sich eine Eigenschaft bei der Veränderung nicht ändert.

## Karte: Eigenschaften erzeugter Ausgaben
quelle: 07_model_testing.pdf, Folien 47-51

Bei generativen Modellen gibt es oft mehrere akzeptable Texte. Tests können stattdessen Eigenschaften wie ein Format oder eine Anzahl prüfen. Unscharfe Kriterien können durch ein Bewertungsmodell beurteilt werden, dessen Urteil von den festgelegten Kriterien abhängt.

## Karte: Simulation und Testabdeckung
quelle: 07_model_testing.pdf, Folien 53-57

Eine Simulation kann beschriftete Paare liefern, wenn ihr interner Zustand als Referenz für die Ausgabe nutzbar ist. Die Eignung hängt von der Simulationsqualität ab. Abdeckung lässt sich anhand relevanter Fähigkeiten und Eingabegruppen betrachten.

## Ablauf: Erwartete Ausgaben über eine Beziehung prüfen
nach: Metamorphe Tests und das Orakelproblem
quelle: 07_model_testing.pdf, Folien 40-45

```json
{
  "id": "metamorphe-relation",
  "visual": {
    "kind": "graph",
    "directed": true,
    "nodes": [
      { "id": "x", "label": "x", "x": 19, "y": 9, "note": "Original" },
      { "id": "gx", "label": "g(x)", "x": 19, "y": 43, "note": "verändert" },
      { "id": "ox", "label": "O(x)", "x": 78, "y": 9, "note": "erste Ausgabe" },
      { "id": "ogx", "label": "O′", "x": 78, "y": 43, "note": "zweite Ausgabe" }
    ],
    "edges": [
      { "to": "gx", "label": "Eingabe ändern", "from": "x" },
      { "to": "ox", "from": "x" },
      { "to": "ogx", "from": "gx" },
      { "to": "ogx", "label": "Ausgaben vergleichen", "from": "ox" }
    ]
  },
  "steps": [
    {
      "title": "Originaleingabe auswerten",
      "text": "Das Modell erzeugt einen Ausgangswert für die unveränderte Eingabe.",
      "highlights": [
        { "kind": "graph-edge", "from": "x", "to": "ox", "role": "active" }
      ]
    },
    {
      "title": "Verwandte Eingabe bilden",
      "text": "Ein gleichbedeutender Ausdruck sollte zum gleichen Sentiment führen. Die geänderte Eingabe wird ebenfalls ausgewertet.",
      "highlights": [
        { "kind": "graph-edge", "from": "x", "to": "gx", "role": "active" },
        { "kind": "graph-edge", "from": "gx", "to": "ogx", "role": "active" }
      ]
    },
    {
      "title": "Beziehung testen",
      "text": "Vergleiche die beiden Vorhersagen. Bei einem bedeutungsgleichen Ersatz lautet die Erwartung Gleichheit, bei einer Negation mit umgekehrter Bedeutung eine entsprechende Änderung der Ausgabe.",
      "highlights": [
        { "kind": "graph-edge", "from": "ox", "to": "ogx", "role": "active" },
        { "kind": "graph-node", "node": "ox", "role": "target" },
        { "kind": "graph-node", "node": "ogx", "role": "target" }
      ]
    }
  ]
}
```

## Frage: Welche Frage beantwortet die Auswertung eines Slices?
id: slice
quelle: 07_model_testing.pdf, Folien 16-19

Wie gut das Modell für eine definierte Teilgruppe der Eingaben funktioniert.

## Frage: Wie hilft ein metamorpher Test beim fehlenden Testorakel?
id: metamorph-orakel
quelle: 07_model_testing.pdf, Folien 35, 40-45

Er prüft die erwartete Beziehung der Ergebnisse vor und nach einer Eingabeänderung, ohne für jede Eingabe eine vollständige Referenzausgabe zu brauchen.

## Frage: Warum prüft man bei generativen Modellen oft Eigenschaften der Ausgabe?
id: eigenschaften-testen
quelle: 07_model_testing.pdf, Folien 47-51

Für dieselbe Eingabe können mehrere verschiedene Ausgaben akzeptabel sein.

## Aufgabe: Metamorphe Tests entwerfen
id: invariante-sentiment
quelle: 07_model_testing.pdf, Folien 40-45

Ein Modell bewertet kurze Rezensionen als positiv oder negativ. Formuliere je ein Eingabepaar für eine Änderung, die das Sentiment erhalten soll, und eine, bei der es sich umkehren soll. Gib die erwartete Beziehung der Modellantworten an.
