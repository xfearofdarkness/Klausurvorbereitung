---
id: entscheidungsbaeume
title: Entscheidungsbäume und ID3
icon: 🌳
---

## Karte: Mit einem Baum klassifizieren
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folien 4-5

Ein innerer Knoten testet ein Attribut. Der Zweig zum passenden Attributwert führt zum nächsten Knoten. Am Blatt steht die Klasse. Die Klassifikation beginnt an der Wurzel.

## Karte: Top-down-Induktion mit ID3
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folien 10, 20, 26

Der Wurzel werden zunächst alle Trainingsbeispiele zugewiesen. Sind sie an einem Knoten alle derselben Klasse zugeordnet, wird dieser zum Blatt. Sonst wählt ID3 das Attribut mit dem höchsten Informationsgewinn und verteilt die Beispiele auf die passenden Kindknoten. Die gierige Auswahl garantiert kein globales Optimum.

## Karte: Binäre Entropie
tag: formel
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folien 16-17

Für die Anteile \(p_+\) und \(p_-\) gilt \(\mathrm{Ent}(S)=-p_+\log_2 p_+-p_-\log_2 p_-\) mit \(0\cdot\log_2 0=0\). Die Entropie ist 0 bei einer reinen Klasse und 1 bei gleich vielen positiven und negativen Beispielen.

## Karte: Informationsgewinn
tag: formel
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folien 20-23

\[\mathrm{Gain}(S,A)=\mathrm{Entropy}(S)-\sum_{v\in\mathrm{Values}(A)}\frac{\lvert S_v\rvert}{\lvert S\rvert}\mathrm{Entropy}(S_v)\]

\(S_v\) enthält die Beispiele mit Attributwert \(v\). Das Gewicht jeder Teilmenge ist ihr Anteil an der Stichprobe \(S\).

<table>
  <caption>Attributwahl im Folienbeispiel</caption>
  <thead>
    <tr><th scope="col">Attribut</th><th scope="col">Gain</th></tr>
  </thead>
  <tbody>
    <tr><td>Kappenform</td><td>0,031</td></tr>
    <tr><td>Ringanzahl</td><td>0,025</td></tr>
    <tr><td>Kappenfarbe</td><td><b>0,435</b></td></tr>
    <tr><td>Ringform</td><td>0,076</td></tr>
  </tbody>
</table>

## Karte: Überanpassung und Pruning
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folien 44-45, 47

Bei Überanpassung hat eine Hypothese einen geringeren Trainingsfehler, aber einen höheren wahren Fehler als eine Alternative. Beim Reduced Error Pruning wird ein Teilbaum durch ein Blatt ersetzt, wenn dies die Qualität auf separaten Validierungsdaten am besten erhält oder verbessert. Die Schritte enden, sobald weiteres Beschneiden die Qualität mindert.

## Karte: Kontinuierliche und vielwertige Attribute
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folien 56-57, 59

Für kontinuierliche Attribute kommen Schwellen zwischen benachbarten sortierten Werten mit unterschiedlichen Klassen infrage. Der Informationsgewinn kann Merkmale mit vielen Ausprägungen bevorzugen. Gain Ratio ist ein alternatives Auswahlmaß.

## Ablauf: Eine Instanz durch den Entscheidungsbaum verfolgen
nach: Mit einem Baum klassifizieren
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folien 4-6

```json
{
  "id": "pilz-pfad",
  "visual": {
    "kind": "graph",
    "directed": true,
    "nodes": [
      { "id": "c", "label": "F", "x": 50, "y": 6, "note": "Kappenfarbe" },
      { "id": "r", "label": "R", "x": 39, "y": 28, "note": "Ringform" },
      { "id": "a", "label": "Ja", "x": 15, "y": 53 },
      { "id": "n", "label": "Nein", "x": 54, "y": 53 },
      { "id": "rot", "label": "Ja", "x": 84, "y": 28 }
    ],
    "edges": [
      { "to": "r", "label": "weiß", "from": "c" },
      { "to": "rot", "label": "rot", "from": "c" },
      { "to": "a", "label": "aufsteigend", "from": "r" },
      { "to": "n", "label": "hängend", "from": "r" }
    ]
  },
  "steps": [
    {
      "title": "An der Wurzel beginnen",
      "text": "Im Folienbeispiel hat die Instanz eine weiße Kappe und einen hängenden Ring. Die Grafik zeigt den dafür relevanten Ausschnitt.",
      "highlights": [
        { "kind": "graph-node", "node": "c", "role": "active" }
      ]
    },
    {
      "title": "Zweig für Weiß wählen",
      "text": "Weiß führt zum Attribut Ringform. Dort wird der nächste Merkmalswert der Instanz gelesen.",
      "highlights": [
        { "kind": "graph-edge", "from": "c", "to": "r", "role": "active" },
        { "kind": "graph-node", "node": "r", "role": "active" }
      ]
    },
    {
      "title": "Klasse am Blatt ablesen",
      "text": "Der hängende Ring führt zum Blatt „Nein“. Das ist die Modellvorhersage für die gezeigte Instanz.",
      "highlights": [
        { "kind": "graph-edge", "from": "c", "to": "r", "role": "done" },
        { "kind": "graph-edge", "from": "r", "to": "n", "role": "done" },
        { "kind": "graph-node", "node": "n", "role": "target" }
      ]
    }
  ]
}
```

## Karte: Pruning an Regeln statt an Teilbäumen
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folien 50-53

Beim Rule Post-Pruning wird jeder Pfad zum Blatt als Regel geschrieben. Dann lassen sich Bedingungen einzeln prüfen und entfernen. Die Regeln werden anschließend für die Anwendung geordnet. So kann dieselbe Entscheidung in einem Kontext erhalten bleiben und in einem anderen entfallen.

## Karte: Kosten und fehlende Attributwerte
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folien 61, 63

Wenn Attribute unterschiedlich teuer zu ermitteln sind, kann die Auswahl Kosten zusätzlich zum Informationsgewinn berücksichtigen. Fehlende Werte lassen sich laut Folien durch häufige Werte ersetzen oder nach Wahrscheinlichkeiten anteilig auf die Zweige verteilen.

## Frage: Wie liefert ein Entscheidungsbaum die Vorhersage für eine neue Instanz?
id: baum-vorhersage
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folien 4-5

Von der Wurzel aus folgt man bei jedem Attributtest dem passenden Zweig. Das erreichte Blatt liefert die Klasse.

## Frage: Wann beträgt die binäre Entropie 0 bzw. 1?
id: entropie-extreme
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folie 16

Sie ist 0, wenn alle Beispiele dieselbe Klasse haben, und 1, wenn beide Klassen gleich häufig sind.

## Frage: Wie wählt ID3 sein Entscheidungsattribut für einen Knoten?
id: id3-attributwahl
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folie 20

Es nimmt das Attribut mit der größten Abnahme der Entropie nach Gewichtung der entstehenden Teilmengen.

## Frage: Woran misst Reduced Error Pruning den Effekt einer Beschneidung?
id: reduced-error-pruning
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folie 47

An der Klassifikationsgüte auf einer separaten Validierungsmenge.

## Frage: Wie bestimmt man Kandidaten für Schwellen eines kontinuierlichen Attributs?
id: schwellenwerte
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folie 57

Man sortiert die Werte und prüft Schwellen zwischen benachbarten Werten mit unterschiedlichen Klassen.

## Aufgabe: Wurzel eines Entscheidungsbaums
id: id3-trennmerkmal
quelle: uebung_02.pdf, Aufgabe 4

Vier Beispiele haben die Merkmale Form und Farbe sowie die Zielklasse. Rund, rot und rund, blau sind beide positiv. Eckig, rot und eckig, blau sind beide negativ. Berechne für Form und Farbe den Informationsgewinn. Welches Merkmal wählt ID3 für die Wurzel?
