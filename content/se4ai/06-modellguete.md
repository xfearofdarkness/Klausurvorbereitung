---
id: modellguete
title: Modellgüte und verlässliche Messung
icon: 📏
---

## Karte: Metrik und Anwendungsziel
quelle: 06_accuracy.pdf, Folien 16-19

Ein Accuracy-Wert bekommt seine Bedeutung durch die Aufgabe, eine Referenz und die Kosten verschiedener Fehlklassifikationen. Die Folien nennen die häufigste Klasse und einfache Heuristiken als Baselines. Ein Vergleich mit menschlichen Einschätzungen oder einem gedachten Orakel kann eine obere Referenz liefern.

## Karte: Messung operationalisieren
quelle: 06_accuracy.pdf, Folien 31-32, 36

Eine nachvollziehbare Messung benennt die Zielgröße, die Datenerhebung und die Berechnung aus den Daten. Konstruktvalidität fragt, ob die Messung die beabsichtigte Zielgröße trifft. Externe Validität fragt nach der Übertragbarkeit auf andere Kontexte.

## Karte: Generalisierung und Datentrennung
quelle: 06_accuracy.pdf, Folien 43-48

Overfitting bedeutet gute Anpassung an Trainingsdaten bei schlechter Übertragbarkeit. Underfitting zeigt sich in schlechter Anpassung an die Daten. Validierungsdaten unterstützen die Modellwahl und Abstimmung von Hyperparametern. Sobald diese Daten die Abstimmung beeinflussen, braucht die abschließende Evaluierung einen separaten Testsatz.

## Karte: Repräsentativität und Datenlecks
quelle: 06_accuracy.pdf, Folien 52, 58, 60-64

Testdaten sollen die spätere Einsatzverteilung abbilden, die sich über die Zeit verschieben kann. Label Leakage gibt dem Modell über Eingaben das Ziel oder eng damit verbundene Informationen. Data Leakage kann entstehen, wenn Testdaten über Überschneidungen, Vorverarbeitung oder wiederholte Abstimmung in die Entwicklung einfließen.

## Ablauf: Aus „zufrieden“ eine messbare Größe machen
nach: Messung operationalisieren
quelle: 06_accuracy.pdf, Folien 31-34

```json
{
  "id": "messung-drei-schritte",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "Messplan aus der Vorlesung",
        "layout": "table",
        "values": [
          [
            "Zufriedenheit",
            "1 bis 5 Sterne"
          ],
          [
            "Stichprobe",
            "2 % täglich"
          ],
          [
            "Bericht",
            "Mittelwert über 7 Tage"
          ]
        ],
        "colLabels": [
          "Teil",
          "Festlegung"
        ]
      }
    ]
  },
  "steps": [
    {
      "title": "Zielgröße festlegen",
      "text": "Die Zufriedenheit wird durch eine Bewertung auf einer Skala von einem bis fünf Sternen erfasst.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 0, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 1, "role": "target" }
      ]
    },
    {
      "title": "Erhebung festlegen",
      "text": "Die Folie wählt täglich zufällig zwei Prozent der Zielgruppe für eine kurze Befragung aus.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 0, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 1, "role": "target" }
      ]
    },
    {
      "title": "Berechnung angeben",
      "text": "Berichtet wird die mittlere Bewertung aus den in den letzten sieben Tagen eingegangenen Antworten.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 0, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 1, "role": "result" }
      ]
    }
  ]
}
```

## Frage: Welche Information liefert eine einfache Baseline bei der Bewertung eines Modells?
id: baseline
quelle: 06_accuracy.pdf, Folien 17, 19

Sie zeigt, welche Vorhersagegüte bereits mit einem einfachen Verfahren wie der häufigsten Klasse erreichbar ist.

## Frage: Welche drei Angaben definieren ein reproduzierbares Messverfahren?
id: messverfahren
quelle: 06_accuracy.pdf, Folie 32

Was gemessen wird, welche Daten wie erhoben werden und wie die Messgröße daraus berechnet wird.

## Frage: Warum bleibt nach Hyperparameterwahl anhand der Validierungsdaten ein separater Testsatz erforderlich?
id: hyperparameter-und-test
quelle: 06_accuracy.pdf, Folien 47-48

Die Auswahl kann bereits auf Besonderheiten der Validierungsdaten überangepasst sein. Der separate Testsatz ermöglicht eine abschließende Prüfung auf ungesehenen Daten.

## Frage: Wie unterscheiden sich Label Leakage und Einschleusen von Testdaten?
id: leakage
quelle: 06_accuracy.pdf, Folien 60-63

Bei Label Leakage enthalten Eingaben die Zielinformation oder einen nahen Stellvertreter. Beim Einschleusen von Testdaten beeinflussen vorgesehene Testbeispiele schon die Entwicklung des Modells.

## Aufgabe: Systemqualität messbar machen
id: support-metrik
quelle: 06_accuracy.pdf, Folien 31-32, 34-35

Ein Modell sortiert Supportanfragen nach Themen. Das Team möchte wissen, ob das Gesamtsystem die Bearbeitung beschleunigt. Lege fest, welche Größe du misst, wie du die Daten erhebst und wie du das Ergebnis daraus berechnest.
