---
id: regression
title: Lineare Regression und Vorhersagefehler
icon: 📈
---

## Karte: Reelle Zielwerte vorhersagen
quelle: ML08-Regression_OER_final.pdf, Folien 6-10, 12-13

Regression lernt aus beschrifteten Beispielen eine Funktion für einen kontinuierlichen Zielwert. Bei linearer Regression mit einem Merkmal ist die Vorhersage \(\hat y=w_0+w_1 x\). Bei mehreren Merkmalen kommt für jedes ein gewichteter Term hinzu.

## Karte: Kleinste Quadrate
quelle: ML08-Regression_OER_final.pdf, Folien 14-22

Das Residuum ist die Abweichung von Vorhersage und beobachtetem Wert. Der Lernalgorithmus minimiert die Summe der quadrierten Residuen. In der linearen Herleitung werden die partiellen Ableitungen null gesetzt. Alternativ wird Gradientenabstieg eingesetzt.

## Karte: MAE und MSE
quelle: ML08-Regression_OER_final.pdf, Folien 24-27

MAE mittelt absolute Fehler. MSE mittelt quadrierte Fehler und gewichtet größere Abweichungen stärker. Beide Maße lassen sich auf getrennten Testdaten berechnen.

## Karte: Bestimmtheitsmaß
quelle: ML08-Regression_OER_final.pdf, Folien 28-32

Für \(R^2\) wird die Fehlerquadratsumme des Modells zur Fehlerquadratsumme der konstanten Vorhersage mit dem Mittelwert ins Verhältnis gesetzt. \(R^2=1\) entspricht perfekten Vorhersagen. Für die in der Vorlesung angegebene Restfehler-Form liefert die Mittelwertvorhersage 0. Ein höherer Fehler führt zu einem negativen Wert.

## Karte: Ridge und lokale Modelle
quelle: ML08-Regression_OER_final.pdf, Folien 37-42

Ridge ergänzt die Fehlerfunktion durch eine Strafe für große Koeffizienten. Lokal gewichtete Regression passt eine Funktion für die Umgebung des Anfragepunkts an. Nahe Beobachtungen beeinflussen den Fit stärker.

## Karte: Bäume und Netze für Regression
quelle: ML08-Regression_OER_final.pdf, Folien 44-48

Regressionsbäume liefern reelle Werte in den Blättern. CART prüft bei numerischen Attributen binäre Trennungen. Ein Netz für Regression benötigt eine Ausgabe für kontinuierliche Werte.

## Ablauf: Wie Quadrat und Betrag auf Fehlervorhersagen reagieren
nach: MAE und MSE
quelle: ML08-Regression_OER_final.pdf, Folien 25-27

```json
{
  "id": "residuen-fehler",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "Drei Fälle aus der Fehlertabelle",
        "layout": "table",
        "values": [
          [
            "5,9",
            "5,2",
            "0,7",
            "0,49"
          ],
          [
            "4,6",
            "4,8",
            "0,2",
            "0,04"
          ],
          [
            "1,2",
            "4,1",
            "2,9",
            "8,41"
          ]
        ],
        "colLabels": [
          "Ziel",
          "Prognose",
          "Betrag",
          "Quadrat"
        ]
      }
    ]
  },
  "steps": [
    {
      "title": "Vorhersage mit Ziel vergleichen",
      "text": "Im ersten Fall beträgt die Differenz 0,7. Den Betrag verwenden wir für den absoluten Fehler.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 0, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 1, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 2, "role": "target" }
      ]
    },
    {
      "title": "Große Abweichung quadrieren",
      "text": "Im dritten Fall ist der Betrag 2,9. Beim Quadrieren wächst sein Beitrag auf 8,41.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 2, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 3, "role": "target" }
      ]
    },
    {
      "title": "Die richtige Spalte mitteln",
      "text": "Für MAE werden die Beträge, für MSE die Quadrate über alle Beispiele des Testsatzes gemittelt.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 2, "role": "compare" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 2, "role": "compare" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 2, "role": "compare" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 3, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 3, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 3, "role": "result" }
      ]
    }
  ]
}
```

## Frage: Was minimiert die Methode der kleinsten Quadrate?
id: fit-ziel
quelle: ML08-Regression_OER_final.pdf, Folien 12, 14

Die Summe der Quadrate aus den Abweichungen zwischen Vorhersagen und Zielwerten.

## Frage: Worin unterscheidet sich die Berechnung von MAE und MSE?
id: mae-mse
quelle: ML08-Regression_OER_final.pdf, Folien 25-27

MAE mittelt Beträge, MSE mittelt Quadrate der Abweichungen.

## Frage: Welche Referenz nutzt das Bestimmtheitsmaß?
id: r2-baseline
quelle: ML08-Regression_OER_final.pdf, Folien 28-32

Die Fehlerquadratsumme der Mittelwertvorhersage.

## Aufgabe: MAE und MSE berechnen
id: fehler-auswerten
quelle: ML08-Regression_OER_final.pdf, Folien 25-27

Die Zielwerte lauten 4, 6 und 11, die Vorhersagen 5, 6 und 8. Berechne die Residuen sowie MAE und MSE.
