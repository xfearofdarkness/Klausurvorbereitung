---
id: modell-und-system
title: ML-Modelle als Systemkomponenten
icon: 🧩
---

## Karte: Modell und Produkt
quelle: 01_Intro.pdf, Folien 14-15, 37

Die Vorlesung behandelt ein ML-Modell als Teil eines größeren Produkts. Die Produktentwicklung berücksichtigt neben der Vorhersagegüte auch Kosten, Skalierung, Stabilität, Betrieb und Wartung. Sie braucht Fachkenntnisse aus der Modellierung, Softwareentwicklung und weiteren Rollen.

## Karte: Lernen aus Daten und Einsatzumgebung
quelle: 01_Intro.pdf, Folien 30-33

Gelerntes Verhalten entsteht durch Verallgemeinerung aus Beobachtungen. Ein Modell kann auf Testdaten im Mittel gut abschneiden und dennoch im Betrieb unerwartete Fehler machen. Das System muss falsche Vorhersagen tolerieren und seine Auswirkungen auf die Umgebung berücksichtigen.

## Karte: Genauigkeit, Korrektheit und Nutzen
quelle: 02_risk_lecture.pdf, Folien 27-28

Genauigkeit beschreibt die Güte der Vorhersagen. Korrektheit fragt nach der Übereinstimmung mit der Spezifikation. Nützlichkeit fragt nach der Eignung für den gewünschten Einsatz. Die Vorlesung ordnet Spezifikationsprüfung der Verifikation und Nutzenprüfung der Validierung zu.

## Karte: Risiko und Fehlerbudget
quelle: 02_risk_lecture.pdf, Folien 33-34

Risiko berücksichtigt, wie wahrscheinlich ein Schaden ist und wie schwer er wäre. Ein Fehlerbudget legt fest, welches Maß an Fehlern oder Ausfallzeiten akzeptiert wird. Die Vorlesung stellt die zusätzliche Zuverlässigkeit den Kosten und dem Aufwand gegenüber.

## Karte: Zuverlässigkeit und Folgen von Fehlern
quelle: 02_risk_lecture.pdf, Folien 41-42

Modellverbesserungen und robustere Modelle können Fehler unwahrscheinlicher machen. Maßnahmen auf Systemebene können die Folgen eines Fehlers mindern, selbst wenn die Vorhersage unverändert bleibt.

## Ablauf: Die Modellpipeline im Transkriptionsdienst
nach: Modell und Produkt
quelle: 01_Intro.pdf, Folie 12

```json
{
  "id": "transkription-im-system",
  "visual": {
    "kind": "graph",
    "directed": true,
    "nodes": [
      { "id": "d", "label": "D", "x": 15, "y": 10, "note": "Trainingsdaten" },
      { "id": "p", "label": "P", "x": 49, "y": 24, "note": "ML-Pipeline" },
      { "id": "m", "label": "M", "x": 83, "y": 10, "note": "Spracherkennung" },
      { "id": "b", "label": "B", "x": 49, "y": 49, "note": "Monitoring" }
    ],
    "edges": [
      { "to": "p", "from": "d" },
      { "to": "m", "from": "p" },
      { "to": "b", "from": "m" },
      { "to": "p", "from": "b" }
    ]
  },
  "steps": [
    {
      "title": "Trainieren",
      "text": "Die ML-Pipeline nutzt Trainingsdaten und stellt die Spracherkennung bereit.",
      "highlights": [
        { "kind": "graph-edge", "from": "d", "to": "p", "role": "active" },
        { "kind": "graph-edge", "from": "p", "to": "m", "role": "active" }
      ]
    },
    {
      "title": "Im Betrieb beobachten",
      "text": "Das Modellmonitoring beobachtet die Spracherkennung. Der ganze Dienst enthält außerdem etwa Upload, Benutzerkonten und Cloud-Verarbeitung.",
      "highlights": [
        { "kind": "graph-edge", "from": "m", "to": "b", "role": "active" },
        { "kind": "graph-node", "node": "b", "role": "active" }
      ]
    },
    {
      "title": "Rückkopplung verstehen",
      "text": "Das Modellmonitoring kann die ML-Pipeline anstoßen. Die Grafik zeigt diesen Ausschnitt aus dem größeren Transkriptionssystem.",
      "highlights": [
        { "kind": "graph-edge", "from": "b", "to": "p", "role": "done" }
      ]
    }
  ]
}
```

## Frage: Welche zusätzlichen Ziele hat die Produktentwicklung neben der Genauigkeit des Modells?
id: modell-produkt-ziele
quelle: 01_Intro.pdf, Folien 15, 37

Sie berücksichtigt etwa Kosten, Skalierbarkeit, Stabilität, Wartbarkeit und den Umgang mit Fehlern.

## Frage: Welche Fragen stellen Validierung und Verifikation?
id: validierung-verifikation
quelle: 02_risk_lecture.pdf, Folien 27-28

Validierung prüft, ob die Software für den Bedarf geeignet ist. Verifikation prüft die Umsetzung gemäß Spezifikation.

## Frage: Welche beiden Größen bestimmen die Einschätzung eines Risikos?
id: risikobegriff
quelle: 02_risk_lecture.pdf, Folie 33

Die Wahrscheinlichkeit und die Schwere des möglichen Schadens.

## Frage: Was legt ein Fehlerbudget fest?
id: fehlerbudget
quelle: 02_risk_lecture.pdf, Folie 34

Ein akzeptiertes Maß an Fehlern, Ausfallzeiten oder vergleichbaren Abweichungen.

## Frage: Worin unterscheidet sich die Abmilderung von Fehlerfolgen von einer Verbesserung des Modells?
id: mitigation-und-zuverlaessigkeit
quelle: 02_risk_lecture.pdf, Folien 41-42

Abmilderung begrenzt die Folgen eines eingetretenen Fehlers. Ein besseres Modell soll die Wahrscheinlichkeit eines Fehlers senken.

## Aufgabe: Modellgüte und Produktqualität
id: empfehlungssystem-pruefen
quelle: Uebung_E1_Aufgaben.pdf, Aufgabe E1 A1-A3

Eine Lernplattform empfiehlt Aufgaben. Im Offline-Test ist bei 88 % der Lernenden unter den fünf Empfehlungen eine später gelöste Aufgabe. Nach der Einführung brechen mehr Lernende das Üben ab. Nenne neben dem Modell drei weitere Systemkomponenten mit ihren Aufgaben, erläutere zwei mögliche Ursachen und formuliere eine messbare Qualitätsanforderung an das Gesamtsystem.
