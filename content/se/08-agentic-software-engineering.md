---
id: agentic-software-engineering
title: Agentic Software Engineering
icon: 🧰
---

## Karte: Unterstützungsstufen und Agentenschleife
quelle: SE1_VL08_Agentic_SE.pdf, Folien 7-11

Codevervollständigung ergänzt den aktuellen Kontext, ein Chat-Assistent antwortet auf einzelne Aufträge, ein Coding-Agent plant und verwendet Werkzeuge über mehrere Schritte. Der Harness stellt Kontext, Werkzeuge, Rechte und Prüfmechanismen für das Modell bereit.

## Karte: Arbeitsumgebung und Lebenszyklus
quelle: SE1_VL08_Agentic_SE.pdf, Folien 12-16

Menschen und Agenten nutzen dieselben Projektartefakte in unterschiedlichen Arbeitsabläufen. Anforderungen, Architektur, Tests und Review unterstützen die Überprüfung der Arbeit. Die Folien unterscheiden Anwendungsfälle über den Lebenszyklus und behandeln Produktivität als kontextabhängig.

## Karte: Grenzen und Risiken
quelle: SE1_VL08_Agentic_SE.pdf, Folien 19-22

Agenten können falsche Annahmen fortschreiben, unsicheren Code erzeugen und unzuverlässige Paketvorschläge machen. Die Folien nennen Sicherheitsanalyse, Freigabe von Abhängigkeiten, minimale Berechtigungen und isolierte Arbeitsumgebungen. Die prüfende Person braucht weiterhin Fachkompetenz.

## Karte: Vom Auftrag zur überprüfbaren Änderung
quelle: SE1_VL08_Agentic_SE.pdf, Folien 24-28

Das Repository hält Anforderungen, Architektur und Entscheidungskontext bereit. Ein Auftrag verweist auf prüfbare Akzeptanzkriterien und legt Grenzen fest. Der Agent arbeitet im Branch und CI prüft die vereinbarten Kriterien.

## Karte: Nachweispaket und Freigabe
quelle: SE1_VL08_Agentic_SE.pdf, Folien 30-32

Ein Nachweispaket verbindet jedes Akzeptanzkriterium mit einer Prüfung und ihrem Ergebnis. Es nennt offene Risiken und geänderte Dateien. Die menschliche Prüfung umfasst Verständnis, Architektur, Sicherheit und Aussagekraft der Tests.

## Ablauf: Akzeptanzkriterien bis zum Review verfolgen
nach: Nachweispaket und Freigabe
quelle: SE1_VL08_Agentic_SE.pdf, Folien 26-32

```json
{
  "id": "anforderung-zum-review",
  "visual": {
    "kind": "graph",
    "directed": true,
    "nodes": [
      { "id": "a", "label": "AK", "x": 21, "y": 10, "note": "Anforderung" },
      { "id": "g", "label": "A", "x": 76, "y": 10, "note": "Auftrag" },
      { "id": "t", "label": "CI", "x": 76, "y": 41, "note": "Prüfungen" },
      { "id": "r", "label": "R", "x": 21, "y": 41, "note": "Review" }
    ],
    "edges": [
      { "to": "g", "from": "a" },
      { "to": "t", "from": "g" },
      { "to": "r", "from": "t" }
    ]
  },
  "steps": [
    {
      "title": "Akzeptanzkriterien als Ausgangspunkt",
      "text": "Der Auftrag verweist auf die Anforderung und auf Regeln für Architektur und Arbeitsumgebung.",
      "highlights": [
        { "kind": "graph-edge", "from": "a", "to": "g", "role": "active" }
      ]
    },
    {
      "title": "Ergebnis prüfen",
      "text": "Das Nachweispaket nennt pro Kriterium den Test oder anderen Nachweis und das Ergebnis der Prüfung.",
      "highlights": [
        { "kind": "graph-edge", "from": "g", "to": "t", "role": "active" },
        { "kind": "graph-node", "node": "t", "role": "active" }
      ]
    },
    {
      "title": "Belege beurteilen",
      "text": "Die prüfende Person kann zu einem Kriterium zurückgehen, den Grenztest lesen und die Freigabe anhand des Nachweises entscheiden.",
      "highlights": [
        { "kind": "graph-edge", "from": "t", "to": "r", "role": "active" },
        { "kind": "graph-node", "node": "r", "role": "target" }
      ]
    }
  ]
}
```

## Frage: Welche Rolle hat der Harness für einen Agenten?
id: harness
quelle: SE1_VL08_Agentic_SE.pdf, Folien 7-11

Er liefert die Arbeitsumgebung mit Projektkontext, Werkzeugen, Grenzen und Prüfmechanismen.

## Frage: Welche Maßnahmen schränken den Aktionsradius eines Agenten ein?
id: agentenrechte
quelle: SE1_VL08_Agentic_SE.pdf, Folien 20-21, 32

Isolierte Umgebung, minimale Rechte und Freigaben vor folgenreichen Aktionen.

## Frage: Was verbindet ein Nachweispaket miteinander?
id: nachweispaket
quelle: SE1_VL08_Agentic_SE.pdf, Folien 30-31

Jedes Akzeptanzkriterium, seine Prüfung und das Ergebnis. Offene Annahmen oder Risiken bleiben sichtbar.

## Aufgabe: Auftrag und Nachweis planen
id: nachweis-vorbereiten
quelle: SE1_VL08_Agentic_SE.pdf, Folien 26-31

Ein Agent soll eine Filteroption ergänzen. Ergebnisse sollen nur passende Einträge enthalten und ein leerer Filter soll alle Einträge zeigen. Formuliere zwei Akzeptanzkriterien, je eine unabhängige Prüfung und Grenzen für Änderungen des Agenten.
