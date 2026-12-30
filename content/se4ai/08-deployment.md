---
id: deployment
title: Deployment, Serving und Modellschnittstellen
icon: 📦
---

## Karte: Ort der Inferenz wählen
quelle: 08_deploying.pdf, Folien 5-12, 26-28

Ein Modell kann als Bibliothek, Dienst, Container oder Cloud-Dienst integriert werden. Der Einsatzort beeinflusst Datenmenge, Latenz, Energiebedarf, Kosten, Offline-Fähigkeit und Aktualisierung. Die Inferenz ist ein Baustein der Gesamtarchitektur.

## Karte: Deployment-Sichten und Varianten
quelle: 08_deploying.pdf, Folien 13-27, 35-37

Architekturmodelle lassen je nach Frage relevante Details hervortreten. Bei statischer Integration wird ein Modell mit dem Produkt ausgeliefert. Auf dem Client kann es unabhängig aktualisiert werden. Beim serverseitigen Einsatz sendet der Client Daten und erhält die Vorhersage zurück.

<table>
  <thead>
    <tr><th scope="col">Variante</th><th scope="col">Inferenz läuft …</th><th scope="col">Ein Update kommt …</th></tr>
  </thead>
  <tbody>
    <tr><td>Statisch</td><td>im Produkt</td><td>mit neuer Produktversion</td></tr>
    <tr><td>Clientseitig</td><td>auf dem Endgerät</td><td>unabhängig vom App-Update</td></tr>
    <tr><td>Serverseitig</td><td>auf einem Dienst</td><td>durch Austausch der Serverversion</td></tr>
  </tbody>
</table>

## Karte: Feature-Erzeugung und Training–Serving Skew
quelle: 08_deploying.pdf, Folien 38-42

Training und Inferenz brauchen übereinstimmende Feature-Definitionen. Geteilte Verarbeitung verringert Unterschiede. Ein Feature Store hilft, Merkmale zentral zu beschreiben, zu versionieren und für Training und Inferenz bereitzustellen.

## Karte: Serving und Entkopplung
quelle: 08_deploying.pdf, Folien 41-46

Serving kann auf Anfragen reagieren, Vorhersagen im Voraus berechnen oder einen Bestand gesammelt verarbeiten. Training und Serving können entkoppelt werden. Verfügbarkeit, Überwachung und Zusammenarbeit beeinflussen die Architekturentscheidung.

## Karte: Modelle zusammensetzen
quelle: 08_deploying.pdf, Folien 49-55

Fachlogik und Inferenz haben getrennte Verantwortlichkeiten. Modelle können parallel kombiniert oder nacheinander auf Teilaufgaben angewandt werden. Eine Kaskade nutzt ein aufwendigeres Verfahren nur für ausgewählte Fälle. RAG ergänzt die Eingabe mit zuvor abgerufenen Informationen.

## Karte: Schnittstelle und Model Card
quelle: 08_deploying.pdf, Folien 58-67

Eine Modellschnittstelle beschreibt Eingabe- und Ausgabetypen. Für den Einsatz braucht ein Team zusätzlich Zweck, Zielverteilung, Einschränkungen, Qualitätsmessungen und Serviceeigenschaften. Model Cards bündeln solche Informationen für weitere Nutzende.

## Ablauf: Feature-Erzeugung zwischen Training und Inferenz abgleichen
nach: Feature-Erzeugung und Training–Serving Skew
quelle: 08_deploying.pdf, Folien 38-42

```json
{
  "id": "features-wiederverwenden",
  "visual": {
    "kind": "graph",
    "directed": true,
    "nodes": [
      { "id": "f", "label": "F", "x": 50, "y": 8, "note": "Feature-Definition" },
      { "id": "t", "label": "T", "x": 20, "y": 35, "note": "Training" },
      { "id": "s", "label": "S", "x": 80, "y": 35, "note": "Serving" }
    ],
    "edges": [
      { "to": "t", "from": "f" },
      { "to": "s", "from": "f" }
    ]
  },
  "steps": [
    {
      "title": "Feature im Training herstellen",
      "text": "Das Modell lernt aus den Merkmalen, die die Trainingsverarbeitung erzeugt.",
      "highlights": [
        { "kind": "graph-edge", "from": "f", "to": "t", "role": "active" }
      ]
    },
    {
      "title": "Dasselbe Merkmal im Betrieb bereitstellen",
      "text": "Die Serving-Seite muss kompatible Merkmale aus den Eingaben bilden.",
      "highlights": [
        { "kind": "graph-edge", "from": "f", "to": "s", "role": "active" }
      ]
    },
    {
      "title": "Definition gemeinsam nutzen",
      "text": "Geteilte Verarbeitung und versionierte Merkmale verringern Abweichungen zwischen merkmalsbildenden Schritten.",
      "highlights": [
        { "kind": "graph-node", "node": "f", "role": "target" },
        { "kind": "graph-edge", "from": "f", "to": "t", "role": "done" },
        { "kind": "graph-edge", "from": "f", "to": "s", "role": "done" }
      ]
    }
  ]
}
```

## Frage: Welche Kriterien beeinflussen die Wahl zwischen Endgerät und Server?
id: inferenz-einsatzort
quelle: 08_deploying.pdf, Folien 28, 35-37

Latenz, verfügbare Ressourcen, Datenmenge, Offline-Anforderungen, Modellaktualisierung und Betriebskosten.

## Frage: Was bezeichnet Training–Serving Skew in der Feature-Erzeugung?
id: skew
quelle: 08_deploying.pdf, Folien 38-40

Training und bereitgestelltes Modell erhalten durch abweichende Verarbeitung unterschiedlich erzeugte Merkmale.

## Frage: Welche Angaben braucht ein Modell über reine Datentypen hinaus?
id: model-card
quelle: 08_deploying.pdf, Folien 62-67

Einsatzzweck, Grenzen, vorausgesetzte Daten, Qualitätsmaße sowie Betriebs- und Risikoeigenschaften.

## Aufgabe: Inferenz für eine Offline-Anwendung planen
id: deployment-entscheiden
quelle: 08_deploying.pdf, Folien 26-28, 35-37

Eine Anwendung muss in einer Halle ohne Netz reagieren. Das Modell wird monatlich aktualisiert. Vergleiche statische, aktualisierbare clientseitige und serverseitige Varianten anhand von Latenz, Aktualisierung und Offline-Fähigkeit.
