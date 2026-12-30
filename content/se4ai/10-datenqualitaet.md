---
id: datenqualitaet
title: Datenqualität, Drift und Dokumentation
icon: 🧹
---

## Karte: Dimensionen der Datenqualität
quelle: 10_data_quality.pdf, Folien 9-14

Die Folien unterscheiden Korrektheit, Vollständigkeit, Eindeutigkeit, Konsistenz und Aktualität. Ein Schema prüft Aufbau und Typen sowie weitere formal formulierbare Bedingungen. Fachliche Plausibilität braucht zusätzliche Information über die Domäne.

## Karte: Schema als Schnittstellenvertrag
quelle: 10_data_quality.pdf, Folien 14-24

Ein Schema legt erwartete Felder, Typen, Wertebereiche und Abhängigkeiten fest. Automatische Prüfungen erkennen ungültige Werte, fehlende Verweise oder doppelte Schlüssel. Auch bei Austauschformaten ohne eingebautes Schema kann nach dem Laden geprüft werden.

## Karte: Fehler erkennen und bereinigen
quelle: 10_data_quality.pdf, Folien 25-32

Platzhalter, Tippfehler, Dubletten oder Werte in der falschen Spalte können formal gültig erscheinen. Qualitätsregeln prüfen Beziehungen zwischen Attributen oder Quellen. Fehler lassen sich nach Regel oder mit menschlicher Unterstützung korrigieren.

## Karte: Schema-, Daten- und Konzeptdrift
quelle: 10_data_quality.pdf, Folien 33-43

Bei Schemadrift ändert sich ein Eingabeformat. Bei Datendrift ändert sich die Verteilung der Eingaben. Bei Konzeptdrift passen zu denselben Eingaben andere erwartete Ausgaben. Produktionsmessungen und Vergleiche über Zeit helfen, schleichende und plötzliche Änderungen festzustellen.

<table>
  <thead>
    <tr><th scope="col">Drift</th><th scope="col">Was sich ändert</th></tr>
  </thead>
  <tbody>
    <tr><td>Schema</td><td>Format, Felder oder Bedeutung der übermittelten Daten</td></tr>
    <tr><td>Daten</td><td>Häufigkeit oder Zusammensetzung der Eingaben</td></tr>
    <tr><td>Konzept</td><td>Erwartete Ausgabe für dieselben Eingaben</td></tr>
  </tbody>
</table>

## Karte: Mit Drift und Datenkaskaden umgehen
quelle: 10_data_quality.pdf, Folien 43-51

Auswertung im Betrieb kann Qualitätsverlust zeigen. Mögliche Reaktionen sind Nachtraining auf aktuellen Daten und Einbezug von Fachleuten. Probleme im Eingang können sich in späteren Verarbeitungsschritten verstärken und zu technischen Schulden anwachsen.

## Karte: Data Cards
quelle: 10_data_quality.pdf, Folien 52-56

Data Cards fassen Eigenschaften, Herkunft und Einschränkungen eines Datensatzes zusammen. Erhebung, Annotation, Änderungen, Repräsentativität und bekannte Verzerrungen helfen nachgelagerten Teams, Datenqualität und Eignung einzuschätzen.

## Ablauf: Drei Fehler in einem Datenbankimport erkennen
nach: Schema als Schnittstellenvertrag
quelle: 10_data_quality.pdf, Folien 14-16

```json
{
  "id": "schema-pruefungen",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "Ausschnitt aus dem Kundenimport",
        "layout": "table",
        "values": [
          [
            "3456",
            "18.2.76",
            "15232"
          ],
          [
            "3456",
            "33.8.81",
            "17121"
          ],
          [
            "3457",
            "11.10.56",
            "94016"
          ]
        ],
        "colLabels": [
          "Kunden-ID",
          "Geburtstag",
          "PLZ"
        ]
      }
    ]
  },
  "steps": [
    {
      "title": "Eindeutigkeit prüfen",
      "text": "Die ersten beiden Zeilen haben dieselbe Kunden-ID. Ein eindeutiger Kundenschlüssel erlaubt das nicht.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 0, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 0, "role": "target" }
      ]
    },
    {
      "title": "Wertebereich prüfen",
      "text": "Der 33. August ist kein gültiges Datum. Das Feld verletzt die erwartete Form eines Datums.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 1, "role": "target" }
      ]
    },
    {
      "title": "Referenz prüfen",
      "text": "17121 kommt in der Adresstabelle des Folienbeispiels nicht vor. Der Verweis kann nicht aufgelöst werden.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 2, "role": "result" }
      ]
    }
  ]
}
```

## Frage: Welche fünf Qualitätsdimensionen unterscheiden die Folien?
id: fuenf-dimensionen
quelle: 10_data_quality.pdf, Folien 9-14

Korrektheit, Vollständigkeit, Eindeutigkeit, Konsistenz und Aktualität.

## Frage: Was unterscheidet Daten-, Schema- und Konzeptdrift?
id: driftarten
quelle: 10_data_quality.pdf, Folie 38

Daten ändern ihre Verteilung, Schema ändert ihre Form, Konzept ändert den erwarteten Zusammenhang von Eingabe und Ausgabe.

## Frage: Was ist eine Datenkaskade?
id: datenkaskade
quelle: 10_data_quality.pdf, Folien 45-50

Ein Datenproblem setzt sich über mehrere Stufen fort und verursacht schwerer korrigierbare Folgeprobleme.

## Frage: Welchem Zweck dient eine Data Card?
id: data-card
quelle: 10_data_quality.pdf, Folien 53-55

Sie beschreibt Datensatz, Erhebung und Einschränkungen, damit andere die Eignung und mögliche Risiken beurteilen können.

## Aufgabe: Datenregeln für Kursbuchungen
id: datenregeln
quelle: 10_data_quality.pdf, Folien 14-16, 26-31

Buchungen enthalten Buchungsnummer, Kursnummer, Teilnehmerzahl und Kursdatum. Formuliere mindestens drei prüfbare Regeln für Eindeutigkeit, gültige Verweise und Wertebereiche. Nenne außerdem ein fachliches Problem, das gültige Datentypen allein nicht erfassen.
