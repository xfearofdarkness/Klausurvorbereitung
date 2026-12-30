---
id: vorgehensmodelle
title: Softwareentwicklung und Vorgehensmodelle
icon: 🧭
---

## Karte: Software Engineering und Entwicklungsprozess
quelle: SE1_VL01_Vorgehensmodelle.pdf, Folien 14, 30-31

Software Engineering umfasst die ingenieurmäßige Entwicklung, Wartung und Weiterentwicklung von Software. Vorgehensmodelle strukturieren Aktivitäten wie Analyse, Entwurf, Implementierung, Test und Deployment. Sie klären Verantwortlichkeiten und erleichtern Projektkontrolle und Kommunikation.

## Karte: Wasserfallmodell
quelle: SE1_VL01_Vorgehensmodelle.pdf, Folien 32-33

Eine Phase beginnt, sobald das Ergebnis der vorherigen vorliegt. Das Modell ist einfach zu verstehen und zu überwachen. Änderungen in früheren Phasen sind aufwendig, deshalb sollten die Anforderungen früh klar sein.

## Karte: V-Modell
quelle: SE1_VL01_Vorgehensmodelle.pdf, Folien 34-35

Das V-Modell ergänzt das Wasserfallmodell um die Qualitätssicherung in Teststufen. Verifikation prüft die korrekte Umsetzung gegenüber vorherigen Phasen, Validierung die Eignung für den Einsatzzweck. Anpassung des Modells und nachträgliche Änderungen der Anforderungen können aufwendig werden.

## Karte: Spiralmodell
quelle: SE1_VL01_Vorgehensmodelle.pdf, Folien 36-37

Jeder Zyklus legt Ziele, Alternativen und Rahmenbedingungen fest, untersucht und reduziert Risiken, realisiert und prüft ein Zwischenprodukt und plant die Fortsetzung. Die wiederholte Risikoprüfung eignet sich für komplexe Systeme. Eine variable Iterationszahl erschwert die Planung von Aufwand und Dauer.

## Karte: Agile Werte
quelle: SE1_VL01_Vorgehensmodelle.pdf, Folie 38

Das agile Manifest räumt Zusammenarbeit zwischen Menschen, funktionierender Software, Zusammenarbeit mit Kunden und Reaktion auf Veränderungen jeweils den höheren Stellenwert ein. Prozesse, Dokumentation, Verträge und Pläne behalten ihren Wert.

## Karte: Scrum
quelle: SE1_VL01_Vorgehensmodelle.pdf, Folien 39-42

Die Arbeit erfolgt in Sprints, in denen sich das Team selbst organisiert. Regelmäßig entstehen funktionsfähige Zwischenstände. Das unterstützt Anpassungen bei geänderten Anforderungen. Der Foliensteckbrief nennt die unmittelbare Eignung für kleine Teams als Einschränkung.

## Ablauf: Von der Analyse zum geprüften Code
nach: Wasserfallmodell
quelle: SE1_VL01_Vorgehensmodelle.pdf, Folien 32-33

```json
{
  "id": "wasserfall-uebergabe",
  "visual": {
    "kind": "graph",
    "directed": true,
    "nodes": [
      { "id": "a", "label": "A", "x": 12, "y": 6, "note": "Analyse" },
      { "id": "e", "label": "E", "x": 37, "y": 19, "note": "Entwurf" },
      { "id": "i", "label": "I", "x": 62, "y": 32, "note": "Implementierung" },
      { "id": "t", "label": "T", "x": 87, "y": 47, "note": "Test" },
      { "id": "w", "label": "W", "x": 51, "y": 65, "note": "Wartung" }
    ],
    "edges": [
      { "to": "e", "from": "a" },
      { "to": "i", "from": "e" },
      { "to": "t", "from": "i" },
      { "to": "w", "from": "t" },
      { "to": "a", "from": "w" }
    ]
  },
  "steps": [
    {
      "title": "Vorgabe übergeben",
      "text": "Aus der Analyse geht die Produktdefinition in den Entwurf. Der Entwurf liefert die Spezifikation für die Implementierung.",
      "highlights": [
        { "kind": "graph-edge", "from": "a", "to": "e", "role": "active" },
        { "kind": "graph-edge", "from": "e", "to": "i", "role": "active" }
      ]
    },
    {
      "title": "Code prüfen",
      "text": "Die Implementierung übergibt den Code an Test und Integration. Anschließend geht der geprüfte Code in die Wartung.",
      "highlights": [
        { "kind": "graph-edge", "from": "i", "to": "t", "role": "active" },
        { "kind": "graph-edge", "from": "t", "to": "w", "role": "active" }
      ]
    },
    {
      "title": "Änderung zurückmelden",
      "text": "Bei einem Änderungswunsch kann die Wartung an frühere Phasen zurückmelden. Der hervorgehobene Rückweg zeigt eine Änderung, die bereits die Analyse betrifft.",
      "highlights": [
        { "kind": "graph-edge", "from": "w", "to": "a", "role": "done" }
      ]
    }
  ]
}
```

## Karte: Vom Product Backlog zum Sprint
quelle: SE1_VL01_Vorgehensmodelle.pdf, Folien 39-42

Der Product Owner priorisiert die User Stories im Product Backlog. Das Team wählt die Inhalte für den anstehenden Sprint. Aus der Arbeit entsteht ein Produktinkrement. Das Burndown Chart zeigt, wie viel geschätzte Arbeit im Sprint verbleibt.

## Frage: Welche Aufgaben erfüllt ein Vorgehensmodell für die Projektorganisation?
id: nutzen-vorgehensmodell
quelle: SE1_VL01_Vorgehensmodelle.pdf, Folie 30

Es gliedert Phasen und Aktivitäten, klärt Verantwortlichkeiten und unterstützt Kommunikation, Planung und Kontrolle.

## Frage: Warum sollten Anforderungen im Wasserfallmodell früh klar sein?
id: wasserfall-aenderungen
quelle: SE1_VL01_Vorgehensmodelle.pdf, Folie 33

Die Phasen bauen aufeinander auf. Änderungen an abgeschlossenen Phasen sind aufwendig.

## Frage: Wie integriert das V-Modell die Qualitätssicherung?
id: v-modell-teststufen
quelle: SE1_VL01_Vorgehensmodelle.pdf, Folie 35

Es ordnet der Entwicklung Teststufen zu und unterscheidet Verifikation von Validierung.

## Frage: Welche vier Aktivitäten umfasst ein Spiralzyklus?
id: spiral-zyklus
quelle: SE1_VL01_Vorgehensmodelle.pdf, Folie 37

Ziele, Alternativen und Rahmenbedingungen festlegen, Risiken bewerten und senken, ein Zwischenprodukt realisieren und überprüfen, den nächsten Zyklus planen.

## Frage: Wer organisiert die Arbeit innerhalb eines Sprints?
id: scrum-sprint
quelle: SE1_VL01_Vorgehensmodelle.pdf, Folie 42

Das Team organisiert die Arbeit während des Sprints selbst.

## Aufgabe: Vorgehensmodell auswählen
id: modell-auswaehlen
quelle: uebung_01_EinfuehrungVorgehensmodelle.pdf, Aufgabe 2

Ein kleines Team entwickelt eine App für die Raumbuchung. Ein erster nutzbarer Stand soll früh erscheinen und der Hausdienst kann jede Woche Rückmeldung geben. Viele Abläufe sind noch offen. Wähle ein geeignetes Vorgehensmodell, begründe die Wahl anhand der Rahmenbedingungen und nenne einen Nachteil.
