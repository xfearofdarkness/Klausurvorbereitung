---
id: lernaufgaben
title: Lernaufgaben und Klassifikation
icon: 🧠
---

## Karte: Aufgabe, Qualitätsmaß und Erfahrung
tag: def
quelle: ML01-Einfuehrung_OER_final.pdf, Folien 31-34

Lernen bedeutet, sich mit Erfahrung \(E\) bei einer Aufgabe \(T\) in Bezug auf ein Qualitätsmaß \(P\) zu verbessern. Beim Dame-Beispiel sind Spiele gegen sich selbst die Erfahrung und der Anteil gewonnener Spiele in der Weltmeisterschaft das Qualitätsmaß.

<table>
  <thead>
    <tr><th scope="col">Rolle</th><th scope="col">Beispiel Dame</th></tr>
  </thead>
  <tbody>
    <tr><td>Aufgabe T</td><td>Dame spielen</td></tr>
    <tr><td>Qualitätsmaß P</td><td>Anteil gewonnener Spiele in der Weltmeisterschaft</td></tr>
    <tr><td>Erfahrung E</td><td>Spiele gegen sich selbst</td></tr>
  </tbody>
</table>

## Karte: Von Trainingsdaten zum Modell
quelle: ML01-Einfuehrung_OER_final.pdf, Folien 38-41

Die Erfahrung liegt meist als Trainingsdatensatz vor. Jedes Element daraus ist eine Instanz. Beim Lernen wird eine zur Aufgabe passende Ausprägung eines Modelltyps anhand der Daten gesucht. Das Qualitätsmaß dient dazu, die gelernte Hypothese zu prüfen, bevor das Modell angewendet wird.

## Karte: Lernarten und Induktion
quelle: ML01-Einfuehrung_OER_final.pdf, Folien 39, 42

Die Folien ordnen Klassifikation dem überwachten und Clustering dem unüberwachten Lernen zu. Als dritte Lernart nennen sie Verstärkungslernen. Induktives Lernen nutzt beobachtete Trainingsbeispiele, um eine Hypothese für unbeobachtete Beispiele aufzustellen.

## Karte: Klassifikation und Regression
quelle: ML02-Klassifikation_OER_final.pdf, Folien 4-6

Klassifikation verwendet ein diskretes Zielattribut mit vordefinierten Klassen. Bei der Regression ist das Zielattribut kontinuierlich. Der Klassifikator lernt aus beschreibenden Attributen und bekannten Zielwerten eine Abbildung für die spätere Vorhersage.

## Karte: Nominal, ordinal und metrisch
quelle: ML02-Klassifikation_OER_final.pdf, Folie 7

Nominale Merkmale lassen sich auf Gleichheit prüfen. Ordinale Merkmale besitzen zusätzlich eine natürliche Ordnung, etwa klein, mittel, groß. Bei metrischen Merkmalen sind numerische Differenzen aussagekräftig.

## Karte: Lernphase und Vorhersagephase
quelle: ML02-Klassifikation_OER_final.pdf, Folie 8

In der Lernphase setzt ein zum Modell passender Algorithmus beschriftete Trainingsdaten in einen trainierten Klassifikator um. Bei der Vorhersage ordnet dieser einer neuen Instanz anhand ihrer beschreibenden Merkmale eine Klasse zu.

## Ablauf: Wie Training und Vorhersage zusammenhängen
nach: Lernphase und Vorhersagephase
quelle: ML02-Klassifikation_OER_final.pdf, Folien 4-8

```json
{
  "id": "klassifikator-zwei-phasen",
  "visual": {
    "kind": "graph",
    "directed": true,
    "nodes": [
      { "id": "data", "label": "D", "x": 20, "y": 8, "note": "Trainingsdaten" },
      { "id": "alg", "label": "L", "x": 59, "y": 8, "note": "Lernalgorithmus" },
      { "id": "model", "label": "M", "x": 59, "y": 29, "note": "Klassifikator" },
      { "id": "new", "label": "N", "x": 20, "y": 47, "note": "neue Instanz" },
      { "id": "y", "label": "K", "x": 83, "y": 47, "note": "Klasse" }
    ],
    "edges": [
      { "to": "alg", "from": "data" },
      { "to": "model", "from": "alg" },
      { "to": "model", "from": "new" },
      { "to": "y", "from": "model" }
    ]
  },
  "steps": [
    {
      "title": "Mit bekannten Zielwerten trainieren",
      "text": "Die Trainingsinstanzen liefern beschreibende Merkmale und das Klassenlabel.",
      "highlights": [
        { "kind": "graph-edge", "from": "data", "to": "alg", "role": "active" }
      ]
    },
    {
      "title": "Modell erhalten",
      "text": "Aus den Beispielen lernt der Algorithmus eine Abbildung von beschreibenden Merkmalen auf Klassen.",
      "highlights": [
        { "kind": "graph-edge", "from": "alg", "to": "model", "role": "active" },
        { "kind": "graph-node", "node": "model", "role": "active" }
      ]
    },
    {
      "title": "Unbekannte Klasse vorhersagen",
      "text": "Beim Anwenden sind nur die Merkmale der neuen Instanz bekannt. Der trainierte Klassifikator gibt eine Klasse aus.",
      "highlights": [
        { "kind": "graph-edge", "from": "new", "to": "model", "role": "active" },
        { "kind": "graph-edge", "from": "model", "to": "y", "role": "active" },
        { "kind": "graph-node", "node": "y", "role": "target" }
      ]
    }
  ]
}
```

## Karte: Anwendungsfelder und Spieldaten
quelle: ML01-Einfuehrung_OER_final.pdf, Folien 10, 19-23

Die Einführung unterscheidet den Einsatz historischer Daten zur Entscheidungsunterstützung, schwer von Hand programmierbare Aufgaben und Programme mit Anpassung an Nutzende. Für Spiele werden Nutzungsdaten, technische Performanzdaten und Daten aus dem Entwicklungsprozess unterschieden.

## Frage: Wofür stehen \(T\), \(P\) und \(E\) in der formalen Lernaufgabe?
id: tpe
quelle: ML01-Einfuehrung_OER_final.pdf, Folie 32

\(T\) steht für die Aufgabe, \(P\) für das Qualitätsmaß und \(E\) für die Erfahrung, mit der sich die Leistung verbessern soll.

## Frage: Was ist eine Instanz in den Trainingsdaten?
id: instanz
quelle: ML01-Einfuehrung_OER_final.pdf, Folien 40-41

Ein einzelnes Element des Datensatzes.

## Frage: Was ist die Grundidee des induktiven Lernens?
id: induktion
quelle: ML01-Einfuehrung_OER_final.pdf, Folie 42

Aus beobachteten Trainingsbeispielen wird auf die allgemeine, auch für unbeobachtete Beispiele gültige Zielfunktion geschlossen.

## Frage: Wie unterscheidet sich das Zielattribut bei Klassifikation und Regression?
id: zielattribut
quelle: ML02-Klassifikation_OER_final.pdf, Folie 4

Bei Klassifikation ist es diskret, bei Regression kontinuierlich.

## Frage: Welche Vergleiche erlauben nominale, ordinale und metrische Attribute?
id: attributskalen
quelle: ML02-Klassifikation_OER_final.pdf, Folie 7

Nominale erlauben Gleichheitsvergleiche. Ordinale lassen sich zusätzlich ordnen. Bei metrischen Attributen sind auch Differenzen aussagekräftig.

## Aufgabe: Lernaufgaben beschreiben
id: lernaufgaben-beschreiben
quelle: uebung_01.pdf, Aufgabe 2

Ein System soll die Beliebtheit neuer Lernvideos vorhersagen. Beschreibe eine mögliche Lernaufgabe mit Aufgabe \(T\), Qualitätsmaß \(P\) und Erfahrung \(E\). Formuliere je eine Variante mit einer diskreten Klasse und einer kontinuierlichen Zielgröße.
