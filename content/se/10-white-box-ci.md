---
id: white-box-ci
title: White-Box-Tests, Test-Doubles und CI
icon: 🧪
---

## Karte: Kontrollfluss und Abdeckung
quelle: SE1_VL10_Qualitaetsmanagement_teil02.pdf, Folien 5-15

C0 verlangt ausgeführte Anweisungen. C1 betrachtet beide Ausgänge von Entscheidungen und Schleifen. C2 betrachtet vollständige Pfade im Kontrollflussgraphen. Schleifen lassen die Pfadanzahl stark steigen, weshalb die Folien Varianten mit null, einem und mehreren Durchläufen zeigen.

## Karte: Abdeckung und Wirksamkeit
quelle: SE1_VL10_Qualitaetsmanagement_teil02.pdf, Folien 16-19

Zweigüberdeckung zeigt erreichte Kontrollflusskanten. Ein Test kann alle Zweige erreichen und dennoch einen fachlichen Randwert auslassen. Beim Mutationstest wird eine kleine Codeänderung erzeugt. Ein wirksamer Test lässt diesen Mutanten scheitern.

## Karte: Abhängigkeiten durch Test-Doubles ersetzen
quelle: SE1_VL10_Qualitaetsmanagement_teil02.pdf, Folien 20-25

Ein Dummy wird nur übergeben. Ein Stub liefert festgelegte Antworten, ein Spy protokolliert Aufrufe, ein Mock prüft erwartete Interaktionen. Ein Fake implementiert das benötigte Verhalten vereinfacht, etwa im Speicher.

## Karte: Reviews, statische Analyse und Tests
quelle: SE1_VL10_Qualitaetsmanagement_teil02.pdf, Folien 26-29

Reviews beurteilen unter anderem Verständnis und Entwurfsentscheidungen. Statische Analyse untersucht Code ohne Aufruf der Funktion und erkennt passende Muster. Ausführungstests prüfen fachliches Verhalten an konkreten Eingaben.

## Karte: Continuous Integration und Qualitätsschranke
quelle: SE1_VL10_Qualitaetsmanagement_teil02.pdf, Folien 30-32

Bei Änderungen prüft eine Pipeline Build, Regressionstests, Abdeckung und statische Analyse. Ein Quality Gate kann den Merge bei Verstößen blockieren. Eine erreichte Kennzahl ersetzt die Prüfung der Testaussagen nicht.

## Karte: Das Testorakel
quelle: SE1_VL10_Qualitaetsmanagement_teil02.pdf, Folien 33-35

Ein Testorakel gibt an, welches Ergebnis als richtig gilt. Der Sollwert soll aus Anforderungen oder einem Testfallplan stammen. Wird er aus dem geprüften Ist-Code abgeleitet, kann der Test vorhandene Fehler als erwartetes Verhalten festschreiben.

## Ablauf: Hundert Prozent Zweige und ein fehlender Test
nach: Abdeckung und Wirksamkeit
quelle: SE1_VL10_Qualitaetsmanagement_teil02.pdf, Folien 10, 16

```json
{
  "id": "ggt-abdeckung",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "Tests für den größten gemeinsamen Teiler",
        "layout": "table",
        "values": [
          [
            "4, 6",
            "2",
            "2"
          ],
          [
            "4, 4",
            "4",
            "4"
          ],
          [
            "4, 0",
            "4",
            "Ausnahme"
          ]
        ],
        "colLabels": [
          "Eingaben",
          "Soll",
          "Ist"
        ]
      }
    ]
  },
  "steps": [
    {
      "title": "Abdeckung der Grundfälle",
      "text": "Die ersten beiden Fälle durchlaufen zusammen beide Ausgänge der Entscheidungen.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 0, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 0, "role": "target" }
      ]
    },
    {
      "title": "Speziellen Eingabewert prüfen",
      "text": "Der Divisor null ist im Beispiel kein eigener Zweig. Er fehlt in den ersten beiden Testfällen.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 0, "role": "target" }
      ]
    },
    {
      "title": "Fachlichen Fehler feststellen",
      "text": "Für ggt(4, 0) erwartet die Folie 4. Die gezeigte Implementierung löst eine Ausnahme aus. Die Zweigabdeckung der ersten beiden Tests bleibt trotzdem vollständig.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 1, "role": "compare" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 2, "col": 2, "role": "result" }
      ]
    }
  ]
}
```

## Frage: Was wird bei C0, C1 und C2 jeweils gezählt?
id: coverage-arten
quelle: SE1_VL10_Qualitaetsmanagement_teil02.pdf, Folien 7, 10, 13

Ausgeführte Anweisungen, ausgeführte Zweige und vollständige Kontrollflusspfade.

## Frage: Wann gilt ein Mutant als getötet?
id: mutationstest
quelle: SE1_VL10_Qualitaetsmanagement_teil02.pdf, Folie 19

Wenn mindestens ein Test der Suite wegen der gezielten Änderung fehlschlägt.

## Frage: Woran unterscheidet man Stub, Spy und Mock?
id: stub-spy-mock
quelle: SE1_VL10_Qualitaetsmanagement_teil02.pdf, Folie 22

Stub liefert vorbereitete Ergebnisse. Spy zeichnet beobachtete Aufrufe auf. Mock hat vorgegebene Erwartungen und prüft sie.

## Frage: Woher sollte ein erwartetes Testergebnis stammen?
id: orakel
quelle: SE1_VL10_Qualitaetsmanagement_teil02.pdf, Folie 34

Aus einer vom zu prüfenden Code unabhängigen Vorgabe, etwa Anforderung oder Testfalltabelle.

## Aufgabe: Einen Grenzwertmutanten prüfen
id: grenzwert-mutant
quelle: SE1_VL10_Qualitaetsmanagement_teil02.pdf, Folien 19, 34

Eine Spezifikation erlaubt eine Buchung bei genau 120 Minuten und verbietet längere Buchungen. Der Code prüft einmal <code>&gt; 120</code> und im Mutanten <code>&gt;= 120</code>. Wähle einen Testwert mit beobachtbarer Abweichung und begründe das erwartete Ergebnis aus der Spezifikation.
