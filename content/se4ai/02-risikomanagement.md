---
id: risikomanagement
title: Risiken, Garantien und Freigabe
icon: 🧭
---

## Karte: Wahrscheinlichkeit und Schadenshöhe
quelle: 02_risk_full.pdf, Folien 41-43, 53-54

Fehlerbudget und Risikoeinschätzung fragen, welches Restrisiko für das System tragbar ist. Eine Maßnahme kann die Fehlerwahrscheinlichkeit senken, eine andere Schäden bei einem Fehler begrenzen. Beide Wirkungen werden getrennt beurteilt.

## Karte: Grenzen von Garantien
quelle: 02_risk_full.pdf, Folien 64-70, 77-79

Eine gemessene Zuverlässigkeit des ML-Modells ist eine empirische Aussage unter den Testbedingungen. Explizite Grenzen an Schnittstellen können bestimmte Systemaktionen verlässlich einschränken. Garantie und Messung beziehen sich deshalb auf unterschiedliche Teile des Systems.

## Karte: Risiko und Nutzen abwägen
quelle: 02_risk_full.pdf, Folien 81-88, 97-100

Die Folien unterscheiden tragbare Risiken mit erwartbarem Nutzen und kaum zu rechtfertigende Risiken. Risikovermeidung verzichtet auf eine Gelegenheit. Andere Maßnahmen können Eintrittswahrscheinlichkeit oder Schaden reduzieren und verursachen eigene Kosten.

## Karte: Maßnahmen entlang der Entwicklung
quelle: 02_risk_full.pdf, Folien 90-96

Menschliche Aufsicht, bessere Anforderungen und Zusammenarbeit helfen, Risiken zu erkennen und zu senken. Tests im Betrieb, Modellversionierung und Rollback unterstützen das Erkennen und Begrenzen von Folgen nach Auslieferung.

<table>
  <caption>Ansatzpunkte vor und nach der Auslieferung</caption>
  <thead>
    <tr><th scope="col">Ziel</th><th scope="col">Schritt aus der Vorlesung</th></tr>
  </thead>
  <tbody>
    <tr><td>Problem früh verstehen</td><td>Anforderungen klären und Risiken identifizieren</td></tr>
    <tr><td>Fehler erkennen</td><td>Reales Verhalten im Betrieb messen</td></tr>
    <tr><td>Schaden begrenzen</td><td>Ein geeignetes früheres Modell wieder bereitstellen</td></tr>
  </tbody>
</table>

## Karte: Identifizieren, bewerten und entscheiden
quelle: 02_risk_full.pdf, Folien 101-110

Gefährdungsanalyse erfasst Risiken vor dem Betrieb. Für die Priorisierung werden Wahrscheinlichkeit und Schadenshöhe betrachtet. Vor der Freigabe wird anhand der verbleibenden Risiken entschieden, ob weitere Maßnahmen nötig sind.

## Frage: Welche zwei Größen kann eine Maßnahme beeinflussen?
id: risikowirkung
quelle: 02_risk_full.pdf, Folien 53-54, 97

Die Wahrscheinlichkeit eines Fehlers und die Schwere seiner Folgen.

## Frage: Was unterscheidet eine garantierte Systemgrenze von empirischer Modellgüte?
id: garantie-messung
quelle: 02_risk_full.pdf, Folien 64-70, 79

Eine explizite Systemgrenze erzwingt eine Bedingung für bestimmte Aktionen. Modellgüte wird unter bestimmten Bedingungen gemessen.

## Frage: Welche Frage steht am Ende der Risikobeurteilung?
id: go-no-go
quelle: 02_risk_full.pdf, Folien 109-110

Ob das verbleibende Risiko bei einer Freigabe akzeptabel ist.

## Aufgabe: Fehlerwahrscheinlichkeit und Folgen trennen
id: restrisiko-bewerten
quelle: 02_risk_full.pdf, Folien 53-54, 97, 109-110

Ein Modell sortiert Nachrichten automatisch in Ordner. Eine Maßnahme soll Fehlzuordnungen seltener machen, eine zweite soll die Folgen einer Fehlzuordnung begrenzen. Beschreibe jeweils eine passende Maßnahme und welche Beobachtung du vor der Freigabe zur Beurteilung brauchst.
