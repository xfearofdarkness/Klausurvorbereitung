---
id: find-s
title: Hypothesenraum und Find-S
icon: 🔍
---

## Karte: Instanzraum und Hypothesenraum
quelle: ML01-Einfuehrung_OER_final.pdf, Folien 56-62

Der Instanzraum umfasst die möglichen Attributkombinationen. Eine Hypothese sagt vorher, welche Instanzen positiv sind. Der Hypothesenraum besteht aus den zulässigen Regeln, zum Beispiel Konjunktionen von Attributbedingungen.

## Karte: Allgemeiner oder spezifischer
quelle: ML01-Einfuehrung_OER_final.pdf, Folien 61-64

Eine Hypothese ist allgemeiner, wenn sie alle positiven Fälle der spezifischeren Hypothese einschließt. Entfernt man eine Attributbedingung in einer UND-Regel, wird die Regel allgemeiner.

## Karte: Find-S Schritt für Schritt
quelle: ML01-Einfuehrung_OER_final.pdf, Folien 63-70

Find-S startet bei der spezifischsten Hypothese. Bei jedem positiven Beispiel prüft es die Bedingungen. Eine passende Bedingung bleibt erhalten, eine verletzte wird nur so weit verallgemeinert, dass das Beispiel abgedeckt ist. Negative Beispiele ändern die Regel nicht.

## Karte: Grenzen und induktive Verzerrung
quelle: ML01-Einfuehrung_OER_final.pdf, Folien 70-76, 78-80

Find-S sucht in einem festgelegten Hypothesenraum und ignoriert negative Beispiele für die Aktualisierung. Rauschen und nicht darstellbare Zielkonzepte können Probleme verursachen. Die induktive Verzerrung beschreibt die Annahmen, mit denen ein Verfahren über beobachtete Fälle hinaus schließt.

## Ablauf: Find-S: eine Bedingung gezielt verallgemeinern
nach: Find-S Schritt für Schritt
quelle: ML01-Einfuehrung_OER_final.pdf, Folien 64-68

```json
{
  "id": "finds-verallgemeinern",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "Vergleich der ersten positiven Beispiele · Ausschnitt",
        "layout": "table",
        "values": [
          [
            "konvex",
            "weiß",
            "weiß"
          ],
          [
            "konvex",
            "weiß",
            "lila"
          ],
          [
            "konvex",
            "weiß",
            "?"
          ]
        ],
        "rowLabels": [
          "x₁ positiv",
          "x₂ positiv",
          "Regel nach x₂"
        ],
        "colLabels": [
          "Kappenform",
          "Kappenfarbe",
          "Lamellenfarbe"
        ]
      }
    ]
  },
  "steps": [
    {
      "title": "Erstes positives Beispiel eintragen",
      "text": "Die spezifischste Hypothese wird auf das erste positive Beispiel erweitert. Der Ausschnitt zeigt drei seiner Bedingungen.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 0, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 1, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 2, "role": "target" }
      ]
    },
    {
      "title": "Zweites Beispiel vergleichen",
      "text": "Kappenform und Kappenfarbe stimmen überein. Bei der Lamellenfarbe widerspricht lila der bisherigen Bedingung weiß.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 2, "role": "compare" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 2, "role": "compare" }
      ]
    },
    {
      "title": "Nur die verletzte Bedingung lockern",
      "text": "Die Lamellenfarbe bleibt offen. Find-S behält Kappenform und Kappenfarbe bei und deckt beide positiven Beispiele ab.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 0, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 1, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 2, "role": "result" }
      ]
    }
  ]
}
```

## Frage: Wann ist eine Hypothese allgemeiner als eine andere?
id: allgemeinere-hypothese
quelle: ML01-Einfuehrung_OER_final.pdf, Folien 61-64

Wenn sie alle Instanzen positiv einordnet, die auch die andere Hypothese positiv einordnet.

## Frage: Wann verallgemeinert Find-S eine Bedingung?
id: finds-aenderung
quelle: ML01-Einfuehrung_OER_final.pdf, Folien 64-68

Wenn ein positives Beispiel sie verletzt. Negative Beispiele verändern die Hypothese nicht.

## Frage: Wozu dient die induktive Verzerrung?
id: induktive-verzerrung
quelle: ML01-Einfuehrung_OER_final.pdf, Folien 73-80

Sie ermöglicht Entscheidungen für unbeobachtete Beispiele durch die gewählten Annahmen über zulässige oder bevorzugte Hypothesen.

## Aufgabe: Eine Regel mit Find-S lernen
id: find-s-regel
quelle: ML01-Einfuehrung_OER_final.pdf, Folien 59-64

Positiv sind (rund, blau, groß) und (rund, grün, groß). Negativ ist (eckig, grün, klein). Führe Find-S aus und gib nach jeder Instanz die aktuelle UND-Regel an.
