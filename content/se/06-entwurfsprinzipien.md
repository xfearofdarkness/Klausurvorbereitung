---
id: entwurfsprinzipien
title: Kopplung, SOLID und Strategy
icon: 🛠️
---

## Karte: Feinentwurf, Kopplung und Kohäsion
quelle: SE1_VL06_Entwurfsmuster.pdf, Folien 5-11

Der Feinentwurf legt Klassen und Zusammenarbeit innerhalb der Architektur fest. Kopplung bezeichnet Abhängigkeiten zwischen Einheiten, Kohäsion den Zusammenhang der Aufgaben innerhalb einer Einheit. Ziel sind wenige enge Außenabhängigkeiten und klar zusammengehörige Aufgaben.

## Karte: Eine Verantwortung und erweiterbares Verhalten
quelle: SE1_VL06_Entwurfsmuster.pdf, Folien 12-14

SRP zielt auf einen Änderungsgrund pro Klasse. OCP zielt darauf, neues Verhalten durch Erweiterung hinzuzufügen, ohne den nutzenden Bestandscode für jede Variante ändern zu müssen.

## Karte: Austauschbarkeit und passende Schnittstellen
quelle: SE1_VL06_Entwurfsmuster.pdf, Folien 15-17

LSP verlangt, dass Untertypen im Vertrag des Obertyps einsetzbar sind. ISP hält Schnittstellen für unterschiedliche Clients klein und passend. DIP richtet Fachlogik und technische Implementierungen an Abstraktionen aus.

## Karte: Vom Prinzip zum Muster
quelle: SE1_VL06_Entwurfsmuster.pdf, Folien 18, 20-23, 26-27

Komposition und Schnittstellen unterstützen austauschbare Teile. Ein Entwurfsmuster beschreibt Problem, Kontext, Lösung und Folgen aus einer wiederkehrenden Situation. Die Folien unterscheiden Struktur-, Erzeugungs- und Verhaltensmuster.

## Karte: Strategy kapselt mehrere Varianten
quelle: SE1_VL06_Entwurfsmuster.pdf, Folien 29-30

Der Kontext kennt eine Schnittstelle und delegiert an die ausgewählte Strategie. Neue Varianten können einzeln getestet oder zur Laufzeit ausgetauscht werden. Dafür entstehen zusätzliche Klassen und eine Stelle muss die Strategie wählen.

## Ablauf: Ein Exportformat austauschen
nach: Strategy kapselt mehrere Varianten
quelle: SE1_VL06_Entwurfsmuster.pdf, Folien 29-30

```json
{
  "id": "strategy-format",
  "visual": {
    "kind": "graph",
    "directed": true,
    "nodes": [
      { "id": "service", "label": "C", "x": 50, "y": 5, "note": "MenuPlanService" },
      { "id": "interface", "label": "S", "x": 50, "y": 27, "note": "MenuExporter" },
      { "id": "pdf", "label": "PDF", "x": 23, "y": 52 },
      { "id": "json", "label": "JS", "x": 77, "y": 52, "note": "JSON" }
    ],
    "edges": [
      { "to": "interface", "from": "service" },
      { "to": "pdf", "from": "interface" },
      { "to": "json", "from": "interface" }
    ]
  },
  "steps": [
    {
      "title": "Kontext und Vertrag finden",
      "text": "Der MenuPlanService verwendet den MenuExporter als gemeinsamen Vertrag.",
      "highlights": [
        { "kind": "graph-edge", "from": "service", "to": "interface", "role": "active" }
      ]
    },
    {
      "title": "PDF wählen",
      "text": "Mit dem PDF-Exporter hinter der Schnittstelle führt der Delegationsaufruf zum PDF-Format.",
      "highlights": [
        { "kind": "graph-edge", "from": "interface", "to": "pdf", "role": "active" },
        { "kind": "graph-node", "node": "pdf", "role": "active" }
      ]
    },
    {
      "title": "Strategie auswechseln",
      "text": "Der JSON-Exporter wird über dieselbe Schnittstelle eingesetzt. Der Kontext behält seine Exportoperation.",
      "highlights": [
        { "kind": "graph-edge", "from": "service", "to": "interface", "role": "active" },
        { "kind": "graph-edge", "from": "interface", "to": "json", "role": "active" },
        { "kind": "graph-node", "node": "json", "role": "target" }
      ]
    }
  ]
}
```

## Frage: Welche Richtung wünschen sich die Folien für Kopplung und Kohäsion?
id: kopplung-kohaesion
quelle: SE1_VL06_Entwurfsmuster.pdf, Folien 9-11

Lose Kopplung zwischen Einheiten und hohe Kohäsion innerhalb einer Einheit.

## Frage: Welche Kernfragen stellen LSP, ISP und DIP?
id: lsp-isp-dip
quelle: SE1_VL06_Entwurfsmuster.pdf, Folien 15-17

Kann ein Untertyp den Obertyp ersetzen? Braucht der Client alle Schnittstellenmethoden? Hängt Fachlogik von einer Abstraktion statt von einem technischen Detail ab?

## Frage: Wie verwendet der Kontext beim Strategy-Muster das Verhalten?
id: strategy-kontext
quelle: SE1_VL06_Entwurfsmuster.pdf, Folie 29

Er hält eine Referenz auf die gemeinsame Strategie-Schnittstelle und delegiert an eine konkrete Implementierung.

## Aufgabe: Exportformat austauschbar machen
id: strategie-erweitern
quelle: SE1_VL06_Entwurfsmuster.pdf, Folien 29-30

Ein Dienst kann Monatsberichte bereits als PDF und JSON ausgeben. Nun kommt CSV hinzu. Beschreibe Kontext, Schnittstelle und konkrete Strategien sowie welche Stellen für das neue Format angepasst werden.
