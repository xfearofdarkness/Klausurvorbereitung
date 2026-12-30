---
id: produktionstests
title: Telemetrie, A/B-Tests und Rollouts
icon: 📡
---

## Karte: Modelle im laufenden System bewerten
quelle: 09-a_testing_in_production.pdf, Folien 6-12

Offline-Testdaten können vom realen Einsatz abweichen. Telemetrie erfasst Verhalten und Ergebnisse im Betrieb. Reale Daten sind besonders aussagekräftig, stellen aber oft keine unmittelbaren korrekten Zielwerte bereit.

## Karte: Vier Arten von Rückmeldung
quelle: 09-a_testing_in_production.pdf, Folien 13-18

Stichproben können nachträglich beschriftet werden. Explizite Meldungen sind oft rar und negativ verzerrt. Implizites Feedback nutzt beobachtete Reaktionen oder Korrekturen. Abwarten ermöglicht einen späteren Vergleich, wenn ein Ergebnis erst mit Zeit bekannt wird.

## Karte: Monitoring und Systemziel
quelle: 09-a_testing_in_production.pdf, Folien 20-27, 29-33

Monitoring betrachtet Modellqualität zusammen mit Ausfallrate, Latenz und weiteren Systemeigenschaften. Invarianten helfen auch bei fehlenden Labels. Modellwerte können als Stellvertreter dienen. Ein Gewinn bei Offline-Genauigkeit garantiert keinen Gewinn beim Systemziel.

## Karte: A/B-Test planen
quelle: 09-a_testing_in_production.pdf, Folien 34-39

Unterschiedliche Varianten werden getrennten Gruppen zugewiesen. Die Variante kann über Feature Flags oder getrennte Deployments gewählt werden. Man beobachtet die vorher definierte Ergebnisgröße pro Gruppe und hält die Zuordnung nachvollziehbar.

## Karte: Unsicherheit beim Vergleich
quelle: 09-a_testing_in_production.pdf, Folien 41-48

Ein größerer Stichprobenmittelwert reicht für ein Urteil nicht aus. Streuung, Stichprobengröße und Versuchsdesign bestimmen, wie belastbar ein Unterschied ist. Die Wahl des Tests hängt von Datentyp und Annahmen ab. Parallele Experimente können sich gegenseitig beeinflussen.

## Karte: Shadow, Canary und schrittweise Einführung
quelle: 09-a_testing_in_production.pdf, Folien 49-54

Bei Shadow laufen beide Modelle. Die sichtbare Antwort kommt vom bisherigen Modell, während die Ausgaben verglichen werden. Bei Canary erhält eine kleine Gruppe die neue Version. Gute Messwerte erlauben schrittweise Ausweitung, ein Rückgang kann einen Rollback auslösen.

## Ablauf: A/B-Daten mit ungleichen Stichproben lesen
nach: Unsicherheit beim Vergleich
quelle: 09-a_testing_in_production.pdf, Folien 38, 41-44, 47

```json
{
  "id": "mittelwerte-ab",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "Vergleich zweier Empfehlungen aus der Vorlesung",
        "layout": "table",
        "values": [
          [
            "bisheriges Modell",
            "2158",
            "3:13 min"
          ],
          [
            "neues Modell",
            "10",
            "3:24 min"
          ]
        ],
        "rowLabels": [
          "A",
          "B"
        ],
        "colLabels": [
          "Variante",
          "Personen",
          "Mittelwert"
        ]
      }
    ]
  },
  "steps": [
    {
      "title": "Mittelwerte vergleichen",
      "text": "Gruppe B bleibt im Mittel länger auf der Seite. Das ist zunächst eine Beobachtung aus dem Versuch.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 2, "role": "compare" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 2, "role": "compare" }
      ]
    },
    {
      "title": "Stichprobengrößen einbeziehen",
      "text": "In Gruppe B wurden nur zehn Personen beobachtet. Deshalb ist ihr Mittelwert weniger stabil als ein Vergleich bloßer Zahlen nahelegt.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 1, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 1, "role": "target" }
      ]
    },
    {
      "title": "Vor einer Entscheidung Unsicherheit prüfen",
      "text": "Für ein Urteil über die Variante braucht es Streuungsangaben oder Verteilungen und einen zum Versuchsdesign passenden Test.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 1, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 2, "role": "result" }
      ]
    }
  ]
}
```

## Frage: Welche Arten von Rückmeldung nennt die Vorlesung?
id: telemetrie-arten
quelle: 09-a_testing_in_production.pdf, Folien 13-18

Beschriftete Produktionsstichproben, explizite Berichte, implizite Reaktionen und spätere Zielwerte.

## Frage: Was wird bei einem A/B-Test pro Gruppe erfasst?
id: ab-auswertung
quelle: 09-a_testing_in_production.pdf, Folien 38-43

Die zuvor festgelegte Ergebnisgröße, ergänzt um Stichprobenumfang und Informationen zur Auswertung.

## Frage: Welche Nutzer sehen beim Shadow bzw. Canary die neue Modellausgabe?
id: shadow-canary
quelle: 09-a_testing_in_production.pdf, Folien 52-53

Bei Shadow verändert sie die sichtbare Antwort nicht. Bei Canary sieht eine begrenzte Gruppe die neue Variante.

## Aufgabe: Ein neues Empfehlungsmodell vergleichen
id: rollout-planen
quelle: 09-a_testing_in_production.pdf, Folien 34-39, 52-54

Ein Dienst will die neue Variante erst im Hintergrund berechnen, dann einer kleinen Gruppe zeigen und später mit der alten Variante vergleichen. Ordne die Schritte Shadow, Canary und A/B zu. Lege eine Zielgröße und ein Kriterium zum Abbruch fest.
