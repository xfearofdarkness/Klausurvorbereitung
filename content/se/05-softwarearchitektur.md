---
id: softwarearchitektur
title: Softwarearchitektur und Sichten
icon: 🏛️
---

## Karte: Entwurf zwischen Anforderung und Code
quelle: SE1_VL05_Softwarearchitektur.pdf, Folien 5-14, 18-20

Architektur beschreibt zentrale Bausteine und ihr Zusammenwirken. Sie macht Entwurfsentscheidungen bezüglich Qualität, Wartbarkeit und Entwicklung sichtbar. Qualitätsszenarien präzisieren einen Reiz, die Bedingungen, die Reaktion und ein messbares Kriterium.

## Karte: Standpunkt und Sicht
quelle: SE1_VL05_Softwarearchitektur.pdf, Folien 22-27, 31-33, 43-45

Stakeholder benötigen unterschiedliche Informationen. Die statische Sicht zeigt Bausteine und ihre Beziehungen, die dynamische ihre Interaktionen, die Verteilungssicht die Zuordnung zu Laufzeitumgebungen und Rechnern.

## Karte: Komponenten und Schnittstellen
quelle: SE1_VL05_Softwarearchitektur.pdf, Folien 35-42

Komponenten kapseln Teile des Systems. Bereitgestellte Schnittstellen zeigen angebotenes Verhalten, benötigte Schnittstellen die Abhängigkeiten. Ports modellieren Kommunikationspunkte von zusammengesetzten Komponenten.

## Karte: Verteilungsdiagramm
quelle: SE1_VL05_Softwarearchitektur.pdf, Folien 45-50

Ein Verteilungsdiagramm zeigt physische oder logische Knoten, installierte Artefakte und Kommunikationswege. In der Mensa-App liegt die Anwendung auf dem Endgerät, das mit dem Backend in seiner Laufzeitumgebung kommuniziert.

## Karte: Schichten, Tiers und Peer-to-Peer
quelle: SE1_VL05_Softwarearchitektur.pdf, Folien 54-60

Schichten trennen Verantwortlichkeiten und bieten Dienste nach oben an. Tiers verteilen Aufgaben auf Einheiten wie Client, Anwendung und Datenhaltung. In Peer-to-Peer-Systemen können Teilnehmer sowohl Dienste nutzen als auch anbieten.

## Karte: MVC, Pipes and Filters und Microservices
quelle: SE1_VL05_Softwarearchitektur.pdf, Folien 61-64

MVC trennt Datenmodell, Ansicht und Bearbeitung. Pipes and Filters leitet Datenströme durch austauschbare Verarbeitungsschritte. Microservices gliedern ein System in unabhängig bereitstellbare Dienste mit eigener fachlicher Verantwortung.

## Karte: Architekturentscheidung dokumentieren
quelle: SE1_VL05_Softwarearchitektur.pdf, Folien 65-66

Ein ADR hält Kontext, Entscheidung, Alternativen und Folgen fest. Im Folienbeispiel kapselt eine Schnittstelle den Zugriff auf die Altkasse, damit der Tagesabschluss testbar bleibt und ein späterer Kassentausch weniger Stellen betrifft.

## Ablauf: Eine Änderung durch MVC verfolgen
nach: MVC, Pipes and Filters und Microservices
quelle: SE1_VL05_Softwarearchitektur.pdf, Folie 61

```json
{
  "id": "mvc-datenansichten",
  "visual": {
    "kind": "graph",
    "directed": true,
    "nodes": [
      { "id": "c", "label": "C", "x": 15, "y": 14, "note": "Controller" },
      { "id": "m", "label": "M", "x": 54, "y": 12, "note": "Modell" },
      { "id": "t", "label": "T", "x": 32, "y": 49, "note": "Tabelle" },
      { "id": "d", "label": "D", "x": 81, "y": 49, "note": "Diagramm" }
    ],
    "edges": [
      { "to": "m", "from": "c" },
      { "to": "t", "from": "m" },
      { "to": "d", "from": "m" }
    ]
  },
  "steps": [
    {
      "title": "Eingabe auslösen",
      "text": "Jemand bearbeitet einen Datenwert in der Tabellenansicht. Der Controller verarbeitet die Eingabe.",
      "highlights": [
        { "kind": "graph-node", "node": "c", "role": "active" }
      ]
    },
    {
      "title": "Modell ändern",
      "text": "Der neue Wert landet im Modell. Es hält die Daten unabhängig von ihrer Anzeige.",
      "highlights": [
        { "kind": "graph-edge", "from": "c", "to": "m", "role": "active" },
        { "kind": "graph-node", "node": "m", "role": "active" }
      ]
    },
    {
      "title": "Sichten aktualisieren",
      "text": "Die vom Modell abhängige Tabelle und das Diagramm zeigen den geänderten Wert.",
      "highlights": [
        { "kind": "graph-edge", "from": "m", "to": "t", "role": "done" },
        { "kind": "graph-edge", "from": "m", "to": "d", "role": "done" },
        { "kind": "graph-node", "node": "t", "role": "target" },
        { "kind": "graph-node", "node": "d", "role": "target" }
      ]
    }
  ]
}
```

## Frage: Welche Frage beantwortet jeweils eine Struktur-, Verhaltens- und Verteilungssicht?
id: architektursichten
quelle: SE1_VL05_Softwarearchitektur.pdf, Folien 23, 27

Welche Bausteine es gibt, wie sie interagieren und wo sie ausgeführt werden.

## Frage: Wie unterscheiden sich bereitgestellte und benötigte Schnittstellen?
id: bereitgestellt-benoetigt
quelle: SE1_VL05_Softwarearchitektur.pdf, Folien 37, 40

Eine bereitgestellte Schnittstelle bietet Dienste an. Über eine benötigte Schnittstelle verlangt die Komponente Dienste von anderen.

## Frage: Welche Informationen gehören in einen ADR?
id: adr
quelle: SE1_VL05_Softwarearchitektur.pdf, Folien 65-66

Kontext, Entscheidung, betrachtete Alternativen und Konsequenzen.

## Aufgabe: Architekturentscheidung für eine Anzeige
id: architekturvarianten
quelle: SE1_VL05_Softwarearchitektur.pdf, Folien 61-66

Ein Bestellsystem soll laufende Bestellungen als Liste und in einer Statistikansicht anzeigen. Änderungen müssen in beiden Ansichten erscheinen. Wähle einen Architekturstil und begründe die Rollen der Bausteine. Formuliere den Kontext und eine Konsequenz für einen ADR.
