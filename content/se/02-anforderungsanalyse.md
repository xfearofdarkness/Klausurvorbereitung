---
id: anforderungsanalyse
title: Anforderungen und Use Cases
icon: 📋
---

## Karte: Benutzer- und Systemanforderungen
quelle: SE1_VL02_Anforderungsanalyse.pdf, Folien 9-12

Benutzeranforderungen beschreiben aus Kundensicht, welche Dienste und Randbedingungen benötigt werden. Systemanforderungen legen Funktionen, Dienste und Beschränkungen detailliert aus technischer Sicht fest. Die Folien verdeutlichen das mit der Buchausleihe und der Prüfung ihrer Voraussetzungen.

## Karte: Funktionale und nichtfunktionale Anforderungen
quelle: SE1_VL02_Anforderungsanalyse.pdf, Folien 13-16

Funktionale Anforderungen beschreiben Dienste, Eingaben, Verarbeitung, Ausgaben und Verhalten. Nichtfunktionale Anforderungen beschreiben Qualitäten wie Performanz, Zuverlässigkeit und Benutzbarkeit.

## Karte: Ermitteln und formulieren
quelle: SE1_VL02_Anforderungsanalyse.pdf, Folien 19-21

Zur Anforderungsanalyse gehören Ermittlung, Formulierung, Validierung und Management. Als Erhebungsmethoden nennen die Folien Interviews, Fragebögen, Fokusgruppen, Beobachtungen, Prototyping und Dokumentenanalyse.

## Karte: Qualität und Priorität von Anforderungen
quelle: SE1_VL02_Anforderungsanalyse.pdf, Folien 22, 25-28

Anforderungen sollen konsistent, eindeutig, vollständig, korrekt, änderbar und nachvollziehbar sein. Bei der Validierung zählt auch, ob sie prüfbar und mit Budget und Technik realisierbar sind. Die Einstufung in essenziell, notwendig oder wünschenswert unterstützt die Releaseplanung. Traceability bezeichnet die Rückverfolgbarkeit über den Entwicklungsprozess.

## Karte: Anwendungsfall und Akteur
quelle: SE1_VL02_Anforderungsanalyse.pdf, Folien 36, 38, 43-44

Ein Use Case bündelt eine zusammenhängende Systemfunktion, mit der Akteure interagieren. Das Diagramm zeigt den Überblick. Die textuelle Beschreibung hält etwa Akteure, Vorbedingungen, Auslöser, Ablauf und Nachbedingungen bei Erfolg und Fehlschlag fest.

## Karte: Include und Extend
quelle: SE1_VL02_Anforderungsanalyse.pdf, Folien 47-48

Ein <code>include</code> bindet einen benötigten Anwendungsfall ein. Ein <code>extend</code> ergänzt einen eigenständig vollständigen Anwendungsfall optional, gegebenenfalls an Erweiterungspunkten und unter Bedingungen.

## Ablauf: Buchausleihe als textuellen Use Case lesen
nach: Anwendungsfall und Akteur
quelle: SE1_VL02_Anforderungsanalyse.pdf, Folien 12, 38-39

```json
{
  "id": "use-case-ausleihe",
  "visual": {
    "kind": "graph",
    "directed": true,
    "nodes": [
      { "id": "start", "label": "1", "x": 50, "y": 5, "note": "Buch ausleihen" },
      { "id": "pruefen", "label": "2", "x": 50, "y": 28, "note": "Berechtigung" },
      { "id": "ja", "label": "3", "x": 21, "y": 53, "note": "registrieren" },
      { "id": "nein", "label": "4", "x": 79, "y": 53, "note": "ablehnen" }
    ],
    "edges": [
      { "to": "pruefen", "from": "start" },
      { "to": "ja", "label": "erfüllt", "from": "pruefen" },
      { "to": "nein", "label": "fehlt", "from": "pruefen" }
    ]
  },
  "steps": [
    {
      "title": "Situation festhalten",
      "text": "Der Nutzer möchte ein Buch ausleihen. Zum Use Case gehören die verfügbaren Exemplare und der aktuelle Stand der Ausleihen.",
      "highlights": [
        { "kind": "graph-node", "node": "start", "role": "active" }
      ]
    },
    {
      "title": "Voraussetzungen prüfen",
      "text": "Ein Exemplar muss verfügbar sein. Der Entleiher muss Mitglied sein und darf die Höchstzahl noch nicht erreicht haben.",
      "highlights": [
        { "kind": "graph-node", "node": "pruefen", "role": "active" }
      ]
    },
    {
      "title": "Nachbedingungen beschreiben",
      "text": "Bei Erfolg sinkt die Zahl freier Exemplare, die Ausleihe wird registriert und das Rückgabedatum gesetzt. Bei fehlender Berechtigung wird die Ausleihe abgelehnt.",
      "highlights": [
        { "kind": "graph-node", "node": "ja", "role": "target" },
        { "kind": "graph-node", "node": "nein", "role": "target" },
        { "kind": "graph-edge", "from": "pruefen", "to": "ja", "role": "active" },
        { "kind": "graph-edge", "from": "pruefen", "to": "nein", "role": "active" }
      ]
    }
  ]
}
```

## Karte: Lastenheft und User Stories
quelle: SE1_VL02_Anforderungsanalyse.pdf, Folien 32-35, 41-42, 51-53

Das Lastenheft bündelt die Sicht des Auftraggebers auf Ziel, Anforderungen und Einsatzbereich. User Stories formulieren Anforderungen aus Sicht einer Rolle. Use Cases beschreiben zusammenhängende Abläufe ausführlicher.

## Frage: Wie unterscheiden sich Benutzeranforderungen von Systemanforderungen?
id: benutzer-system
quelle: SE1_VL02_Anforderungsanalyse.pdf, Folien 10, 12

Benutzeranforderungen beschreiben Dienste und Randbedingungen aus Kundensicht. Systemanforderungen legen Funktionen und Beschränkungen detailliert aus technischer Sicht fest.

## Frage: Worauf zielt der Unterschied zwischen funktionalen und nichtfunktionalen Anforderungen?
id: funktionale-anforderung
quelle: SE1_VL02_Anforderungsanalyse.pdf, Folie 13

Auf die bereitgestellten Funktionen und das Verhalten einerseits, auf deren Qualitätsmerkmale wie Performanz oder Zuverlässigkeit andererseits.

## Frage: Welche Fragen stellt die Validierung an eine Anforderung?
id: anforderungen-validieren
quelle: SE1_VL02_Anforderungsanalyse.pdf, Folie 27

Ob sie den Kundenbedarf abdeckt, verständlich, konsistent, realistisch, prüfbar und ohne Auswirkungen auf andere Anforderungen änderbar ist.

## Frage: Was bedeutet Traceability im Anforderungsmanagement?
id: traceability
quelle: SE1_VL02_Anforderungsanalyse.pdf, Folie 28

Anforderungen lassen sich durch den gesamten Entwicklungsprozess zurückverfolgen.

## Frage: Worin unterscheiden sich <code>include</code> und <code>extend</code>?
id: include-extend
quelle: SE1_VL02_Anforderungsanalyse.pdf, Folien 47-48

<code>include</code> bindet einen benötigten Anwendungsfall ein. <code>extend</code> ergänzt einen vollständigen Anwendungsfall optional.

## Aufgabe: Anforderungen für eine Raumbuchung
id: anforderungen-raumplanung
quelle: uebung_02_anforderungsanalyse.pdf, Aufgabe 2

Studierende sollen freie Gruppenräume finden und buchen können. Der Hausdienst braucht Sperrzeiten für Wartung. Die Suche soll auch bei hohem Andrang schnell reagieren. Formuliere zwei funktionale und eine messbare nichtfunktionale Anforderung. Priorisiere sie und nenne einen offenen Punkt für das nächste Gespräch.
