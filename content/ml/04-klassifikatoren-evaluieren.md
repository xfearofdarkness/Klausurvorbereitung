---
id: klassifikatoren-evaluieren
title: Klassifikatoren evaluieren
icon: 📊
---

## Karte: Quellen von Klassifikationsfehlern
quelle: ML04-EvaluierungKlassifikation_OER_final.pdf, Folien 5-8

Bayes-Fehler entsteht aus der Mehrdeutigkeit in den Daten. Verzerrungsfehler hängt von der Wahl des Modells ab. Varianzfehler entsteht durch die Abhängigkeit von der konkreten Trainingsstichprobe. Die Folien verbinden hohe Verzerrung mit Underfitting und hohe Varianz mit Overfitting.

## Karte: Training, Validierung und Test
quelle: ML04-EvaluierungKlassifikation_OER_final.pdf, Folien 10-14, 17-21

Ziel der Evaluierung ist die Qualität der Vorhersagen für zukünftige Daten. Training und Evaluierung verwenden deshalb getrennte Daten. Bei einer Aufteilung in drei Mengen dient die Validierungsmenge zur Parameterschätzung, während der Testsatz für die abschließende Evaluierung reserviert bleibt.

## Karte: Kreuzvalidierung und Stratifizierung
quelle: ML04-EvaluierungKlassifikation_OER_final.pdf, Folien 22-25

Bei \(k\)-facher Kreuzvalidierung ist in jedem Durchlauf ein anderer Teil Testsatz. Auf dem Rest wird trainiert. Über die \(k\) Fehlerschätzungen wird gemittelt. Bei stratifizierter Aufteilung wird die Klassenverteilung in den Teilen möglichst erhalten.

## Karte: Konfusionsmatrix
quelle: ML04-EvaluierungKlassifikation_OER_final.pdf, Folien 28-30

Die Matrix zählt die Kombinationen aus tatsächlicher und vorhergesagter Klasse. Im binären Fall bezeichnet \(tp\) richtig positive, \(tn\) richtig negative, \(fp\) falsch positive und \(fn\) falsch negative Vorhersagen.

## Karte: Accuracy, Precision, Recall und F1
quelle: ML04-EvaluierungKlassifikation_OER_final.pdf, Folien 32, 34, 36, 39-40

Accuracy zählt den Anteil aller korrekten Vorhersagen. Bei ungleichen Klassen kann sie ein unvollständiges Bild liefern. Precision ist \(\frac{tp}{tp+fp}\) und Recall \(\frac{tp}{tp+fn}\). Das ausgeglichene F1-Maß verbindet Precision \(P\) und Recall \(R\) durch \(F_1=\frac{2PR}{P+R}\).

## Karte: Anwendung und Referenzverfahren
quelle: ML04-EvaluierungKlassifikation_OER_final.pdf, Folien 46-51

Die Wahl der Metrik hängt von den Folgen der Fehlklassifikationen ab. Die Baseline ist ein einfacher, reproduzierbarer Vergleich unter denselben Bedingungen. Ein Beispiel ist die ständige Vorhersage der im Training häufigsten Klasse.

## Ablauf: Precision und Recall aus derselben Matrix lesen
nach: Accuracy, Precision, Recall und F1
quelle: ML04-EvaluierungKlassifikation_OER_final.pdf, Folien 29-32, 36-37

```json
{
  "id": "praezision-recall-ablesen",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "Vorhersage und tatsächliche Klasse",
        "layout": "table",
        "values": [
          [
            4,
            3
          ],
          [
            1,
            2
          ]
        ],
        "rowLabels": [
          "Ja",
          "Nein"
        ],
        "colLabels": [
          "Ja",
          "Nein"
        ],
        "cornerLabel": "vorhergesagt / tatsächlich"
      }
    ]
  },
  "steps": [
    {
      "title": "Richtig positive Fälle finden",
      "text": "Vier Fälle liegen in „Ja“ bei Vorhersage und tatsächlicher Klasse.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 0, "role": "result" }
      ]
    },
    {
      "title": "Precision liest die Zeile",
      "text": "In der Zeile „Ja“ stehen alle positiven Vorhersagen. Von ihnen sind \\(\\frac{4}{4+3}\\approx0{,}57\\) richtig.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 0, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 1, "role": "compare" }
      ]
    },
    {
      "title": "Recall liest die Spalte",
      "text": "In der Spalte „Ja“ stehen alle tatsächlich positiven Fälle. Das Modell findet \\(\\frac4{4+1}=0{,}8\\) davon.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 0, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 0, "role": "compare" }
      ]
    }
  ]
}
```

## Karte: Unsicherheit eines Stichprobenfehlers
quelle: ML04-EvaluierungKlassifikation_OER_final.pdf, Folien 59-63, 66-68

Der beobachtete Fehler hängt von der Teststichprobe ab. Die Folien verwenden näherungsweise ein zweiseitiges Konfidenzintervall, wenn die Stichprobe groß genug und der Fehler hinreichend weit von 0 und 1 entfernt ist. Bei 14 Fehlern in 40 Fällen beträgt der geschätzte Fehler 0,35 und das gezeigte 95-%-Intervall liegt ungefähr zwischen 0,20 und 0,50. Beim Vergleich zweier Modelle können dieselben Testbeispiele die Schwankung der Differenz verringern.

## Frage: Welche drei Anteile des Klassifikationsfehlers unterscheiden die Folien?
id: fehleranteile
quelle: ML04-EvaluierungKlassifikation_OER_final.pdf, Folien 5-7

Bayes-Fehler, Verzerrungsfehler und Varianzfehler.

## Frage: Welche Aufgaben haben Validierungs- und Testdaten?
id: validierung-test
quelle: ML04-EvaluierungKlassifikation_OER_final.pdf, Folien 20-21

Die Validierungsdaten dienen der Parameterschätzung, die Testdaten der unabhängigen abschließenden Evaluierung.

## Frage: Wie entsteht eine Gesamtfehlerschätzung bei \(k\)-facher Kreuzvalidierung?
id: kreuzvalidierung
quelle: ML04-EvaluierungKlassifikation_OER_final.pdf, Folien 22-23

Jede der \(k\) Faltungen wird einmal zum Testen verwendet. Die Schätzung ist der Mittelwert der dabei gemessenen Fehler.

## Frage: Wie unterscheiden sich die Bezugsgrößen von Precision und Recall?
id: precision-recall
quelle: ML04-EvaluierungKlassifikation_OER_final.pdf, Folie 36

Precision bezieht sich auf die vorhergesagten Positiven, Recall auf die tatsächlich Positiven.

## Frage: Wozu dient eine Baseline bei der Evaluierung?
id: baseline-vergleich
quelle: ML04-EvaluierungKlassifikation_OER_final.pdf, Folien 50-51

Sie liefert ein einfaches Referenzergebnis unter denselben Bedingungen, etwa durch die Vorhersage der häufigsten Klasse.

## Aufgabe: Konfusionsmatrix und Metriken
id: klassifikationsmetriken
quelle: ML04-EvaluierungKlassifikation_OER_final.pdf, Folien 29-34, 36, 40

Ein Modell soll fehlerhafte Bauteile erkennen. Von 200 tatsächlich fehlerhaften Teilen erkennt es 150. Von 800 einwandfreien Teilen markiert es 100 fälschlich als fehlerhaft. Stelle die Kontingenztabelle auf und berechne Accuracy, Precision, Recall und F1 für die positive Klasse „fehlerhaft“.
