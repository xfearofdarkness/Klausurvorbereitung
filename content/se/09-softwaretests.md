---
id: softwaretests
title: Teststufen und Black-Box-Tests
icon: 🧪
---

## Karte: Verifikation, Validierung und Fehlerkette
quelle: SE1_VL09_Qualitaetsmanagement_01.pdf, Folien 10-11

Verifikation prüft die Übereinstimmung mit der Spezifikation, Validierung die Erfüllung der Nutzererwartung. Eine menschliche Fehlhandlung kann einen Fehlerzustand im Programm erzeugen. Bei der Ausführung kann der Fehlerzustand eine beobachtbare Fehlerwirkung verursachen.

## Karte: Testfall und Grenzen des Testens
quelle: SE1_VL09_Qualitaetsmanagement_01.pdf, Folien 12, 15

Ein Testfall enthält Vorbedingungen, Aktionen und das erwartete Ergebnis. Tests können vorhandene Fehler zeigen, ihre Abwesenheit lässt sich daraus nicht ableiten. Frühe Tests helfen, Zeit und Aufwand zu sparen.

## Karte: Vier Teststufen
quelle: SE1_VL09_Qualitaetsmanagement_01.pdf, Folien 18-19, 24-25

Unit-Tests prüfen einzelne Komponenten isoliert. Integrationstests prüfen die Kommunikation zwischen Komponenten. Systemtests prüfen das integrierte System gegen seine Anforderungen. Der Akzeptanztest bindet den Kunden in der Zielumgebung ein.

## Karte: Black Box, White Box und Programmausführung
quelle: SE1_VL09_Qualitaetsmanagement_01.pdf, Folien 29, 34, 37

Black-Box-Tests leiten Fälle aus der Spezifikation ab. White-Box-Tests beziehen die interne Logik ein. Eine andere Unterscheidung ist statisch oder dynamisch: Statisches Testen untersucht Artefakte ohne Programmausführung, dynamisches Testen führt das Programm aus.

## Karte: Äquivalenzklassen und Grenzwerte
quelle: SE1_VL09_Qualitaetsmanagement_01.pdf, Folien 39-41

Eine Äquivalenzklasse fasst Eingaben zusammen, für die das gleiche Verhalten erwartet wird. Für jede Klasse wird ein Repräsentant getestet. Grenzwertanalyse ergänzt Fälle am Rand und in seiner unmittelbaren Nachbarschaft, wo die Spezifikation einen Ergebniswechsel vorsieht.

## Karte: Zustandsbasierte Tests
quelle: SE1_VL09_Qualitaetsmanagement_01.pdf, Folien 44-45

Ein Zustandsdiagramm liefert Testfälle aus Startzustand, Ereignis und erwartetem Zustand. Die Überdeckung kann auf Zustände, alle gültigen Übergänge oder zusätzlich auf ungültige Ereignisse in bestimmten Zuständen zielen.

## Ablauf: Ein Grenzfall macht den Fehler sichtbar
nach: Äquivalenzklassen und Grenzwerte
quelle: SE1_VL09_Qualitaetsmanagement_01.pdf, Folien 11, 41, 43

```json
{
  "id": "grenze-guthaben",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "Aufladung bei 145 € Kontostand",
        "layout": "table",
        "values": [
          [
            "5 €",
            "150 €",
            "offen",
            "offen"
          ]
        ],
        "rowLabels": [
          "Testfall"
        ],
        "colLabels": [
          "Betrag",
          "Summe",
          "Soll",
          "Ist"
        ]
      }
    ]
  },
  "steps": [
    {
      "title": "Eingaben am Grenzwert wählen",
      "text": "145 € plus 5 € treffen gleichzeitig den Mindestbetrag und den höchsten erlaubten Endstand.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 0, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 1, "role": "target" }
      ]
    },
    {
      "title": "Soll aus der Spezifikation ableiten",
      "text": "„Höchstens 150 €“ schließt 150 € ein. Der erwartete Ausgang ist eine erfolgreiche Aufladung.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 2, "role": "target" }
      ],
      "values": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 2, "value": "annehmen" }
      ]
    },
    {
      "title": "Abweichung erkennen",
      "text": "Die gezeigte fehlerhafte Implementierung lehnt bereits bei 150 € ab. Der Test macht den Unterschied zwischen erwartetem und tatsächlichem Verhalten sichtbar.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 2, "role": "compare" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 3, "role": "result" }
      ],
      "values": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 3, "value": "ablehnen" }
      ]
    }
  ]
}
```

## Karte: Vom Fall zur automatisierten Prüfung
quelle: SE1_VL09_Qualitaetsmanagement_01.pdf, Folien 46-52

Ein Test setzt den Ausgangszustand, führt die Aktion aus und prüft das beobachtbare Ergebnis. JUnit kann denselben Test mit mehreren Eingabedatensätzen ausführen. Für abgelehnte Operationen kann eine erwartete Ausnahme geprüft werden. Die Folien fassen Eigenschaften geeigneter Unit-Tests mit F.I.R.S.T. zusammen.

## Frage: Was unterscheidet Fehlhandlung, Fehlerzustand und Fehlerwirkung?
id: fehlerkette
quelle: SE1_VL09_Qualitaetsmanagement_01.pdf, Folie 11

Fehlhandlung ist der menschliche Irrtum, Fehlerzustand der Defekt im Programm, Fehlerwirkung die beobachtbare Abweichung beim Ausführen.

## Frage: Was prüfen Unit-, Integrations-, System- und Akzeptanztests?
id: teststufen
quelle: SE1_VL09_Qualitaetsmanagement_01.pdf, Folien 18-19, 24-25

Einzelne Komponenten, ihre Schnittstellen und Interaktionen, das Gesamtsystem gegen seine Anforderungen sowie die Eignung beim Kunden.

## Frage: Woraus werden Black-Box-Testfälle abgeleitet?
id: black-box
quelle: SE1_VL09_Qualitaetsmanagement_01.pdf, Folien 34, 37

Aus der Spezifikation des beobachtbaren Verhaltens ohne Kenntnis der internen Implementierung.

## Frage: Wie ergänzen sich Äquivalenzklassen und Grenzwertanalyse?
id: aequivalenz-und-grenze
quelle: SE1_VL09_Qualitaetsmanagement_01.pdf, Folien 39-41

Äquivalenzklassen liefern repräsentative Eingaben pro erwartetem Verhalten. Grenzwertanalyse prüft gezielt die Übergänge zwischen Klassen.

## Frage: Welche Informationen braucht ein Test eines Zustandsübergangs?
id: zustandsuebergang
quelle: SE1_VL09_Qualitaetsmanagement_01.pdf, Folien 44-45

Den Ausgangszustand, das ausgelöste Ereignis und das erwartete Ergebnis einschließlich Zielzustand.

## Aufgabe: Äquivalenzklassen und Grenzwerte
id: buchungsdauer-testen
quelle: uebung_09_testen_Grundlagen_Black-Box.pdf, Aufgabe 2

Die Dauer einer Raumbuchung wird als ganze Minutenzahl geprüft. 15 bis 90 Minuten werden direkt bestätigt. Bei 91 bis 120 Minuten lautet der Status „Betreuung erforderlich“. Alle anderen Dauern werden abgewiesen. Bestimme Klassen und Grenzwerte und erstelle eine Testfalltabelle mit Eingabe und erwartetem Ergebnis.
