---
id: bayessches-lernen
title: Bayessches Lernen, Naive Bayes und Netze
icon: 🎲
---

## Karte: Prior, Likelihood und Posterior
quelle: ML06-Bayes_OER_final.pdf, Folien 5-10

\[P(h\mid D)=\frac{P(D\mid h)P(h)}{P(D)}\] Der Prior \(P(h)\) drückt Vorwissen zur Hypothese aus. Die Likelihood bewertet, wie gut die Hypothese die Daten erklärt. Der Posterior aktualisiert die Hypothesenwahrscheinlichkeit nach Beobachtung der Daten.

## Karte: MAP und Maximum Likelihood
quelle: ML06-Bayes_OER_final.pdf, Folien 9-10, 14, 16-21

MAP maximiert \(P(D\mid h)P(h)\). Bei gleichen Priors reicht die Likelihood. Die Vorlesung vergleicht einen vollständigen Hypothesenvergleich mit Find-S: Bei rauschfreien Daten und gleichverteilten Priors ist jede mit allen Beispielen konsistente Hypothese eine MAP-Hypothese.

## Karte: Vorhersagen aus Hypothesen
quelle: ML06-Bayes_OER_final.pdf, Folien 25-29, 31-33

Unter dem gezeigten Modell normalverteilter Fehler entspricht Maximum Likelihood bei Regression dem Minimieren der quadrierten Fehler. Der Bayes-Optimal-Klassifikator kombiniert die Vorhersagen aller Hypothesen nach ihrem Gewicht. Gibbs zieht stattdessen eine Hypothese gemäß Posterior und nutzt diese.

## Karte: Naive-Bayes-Regel
quelle: ML06-Bayes_OER_final.pdf, Folien 35-39, 52

Die Merkmale gelten <b>bedingt auf die Klasse</b> als unabhängig. In der Lernphase werden Klassenprior und bedingte Häufigkeiten geschätzt. Bei der Vorhersage gewinnt die Klasse mit dem höchsten Wert von \(P(c_j)\prod_i P(a_i\mid c_j)\).

## Karte: Nullhäufigkeiten glätten
quelle: ML06-Bayes_OER_final.pdf, Folien 47-49

Ein nie beobachteter Attributwert kann ein ganzes Produkt auf null setzen. Die m-Schätzung \(\frac{n_c+mp}{n+m}\) mischt den beobachteten Zähler \(n_c\) mit einer um \(m\) gewichteten Vorannahme \(p\).

## Karte: Bayessche Netze
quelle: ML06-Bayes_OER_final.pdf, Folien 51-54

Ein gerichteter azyklischer Graph stellt Abhängigkeiten zwischen Variablen dar. Ein Knoten nutzt eine Verteilung bedingt auf seine Eltern. Damit kann das Modell gezielt Abhängigkeiten zulassen, die Naive Bayes ausklammert.

## Ablauf: Zwei Klassenscores schrittweise vergleichen
nach: Naive-Bayes-Regel
quelle: ML06-Bayes_OER_final.pdf, Folien 38-42

```json
{
  "id": "naive-bayes-klassenscore",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "Faktoren der zwei Modellklassen",
        "layout": "table",
        "values": [
          [
            "10/14",
            "4/14"
          ],
          [
            "5/10",
            "2/4"
          ],
          [
            "1/10",
            "3/4"
          ],
          [
            "9/10",
            "3/4"
          ],
          [
            "8/10",
            "4/4"
          ],
          [
            "0,0257",
            "0,0804"
          ]
        ],
        "rowLabels": [
          "Prior",
          "Kappenform",
          "Kappenfarbe",
          "Ringanzahl",
          "Ringform",
          "Score"
        ],
        "colLabels": [
          "essbar",
          "giftig"
        ]
      }
    ]
  },
  "steps": [
    {
      "title": "Klassengrößen als Prior einsetzen",
      "text": "In den 14 Trainingsbeispielen gehören zehn zur ersten und vier zur zweiten Klasse.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 0, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 1, "role": "target" }
      ]
    },
    {
      "title": "Bedingte Häufigkeiten wählen",
      "text": "Jede Spalte verwendet Wahrscheinlichkeiten für dieselben beobachteten Merkmale unter der jeweiligen Klasse. Nur Faktoren derselben Spalte werden multipliziert.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 0, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 1, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 0, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 1, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 3, "col": 0, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 3, "col": 1, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 4, "col": 0, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 4, "col": 1, "role": "target" }
      ]
    },
    {
      "title": "Scores statt Einzelmerkmale vergleichen",
      "text": "Der zweite Klassenscore ist größer. Der Klassifikator gibt für diese beschriebene Instanz die zweite Klasse „giftig“ aus.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 5, "col": 0, "role": "compare" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 5, "col": 1, "role": "result" }
      ]
    }
  ]
}
```

## Frage: Wann liefern MAP und Maximum Likelihood dieselbe Auswahl?
id: map-ml
quelle: ML06-Bayes_OER_final.pdf, Folien 8-10

Wenn die verglichenen Hypothesen dieselbe A-priori-Wahrscheinlichkeit haben.

## Frage: Wie unterscheiden sich Bayes-Optimal- und Gibbs-Klassifikator?
id: bayes-gibbs
quelle: ML06-Bayes_OER_final.pdf, Folien 32-33

Bayes-Optimal gewichtet alle Hypothesen. Gibbs zieht eine Hypothese nach dem Posterior und nutzt ihre Vorhersage.

## Frage: Welche Unabhängigkeit setzt Naive Bayes voraus?
id: naive-annahme
quelle: ML06-Bayes_OER_final.pdf, Folien 38, 52

Die Merkmale sind bedingt auf die jeweilige Klasse voneinander unabhängig.

## Frage: Warum glättet man bedingte Wahrscheinlichkeiten?
id: glaettung
quelle: ML06-Bayes_OER_final.pdf, Folien 48-49

Eine fehlende Beobachtung soll nicht automatisch das Produkt für die ganze Klasse auf null setzen.

## Aufgabe: Zwei Klassen nach Naive Bayes vergleichen
id: bayes-produkte
quelle: ML06-Bayes_OER_final.pdf, Folien 38-42

Klasse A hat Prior 0,6, Klasse B Prior 0,4. Zu einer Instanz gehören zwei bedingt unabhängige Merkmale. Ihre bedingten Wahrscheinlichkeiten sind für A 0,2 und 0,5, für B 0,8 und 0,3. Bestimme die vorhergesagte Klasse.
