---
id: verhaltensdiagramme
title: Aktivitäts-, Zustands- und Sequenzdiagramme
icon: 🔀
---

## Karte: Aktivitäten und Kontrollfluss
quelle: SE1_VL04_Verhaltensdiagramme.pdf, Folien 5-9, 12-14

Das Aktivitätsdiagramm verfolgt ausführbare Schritte. Decision und Merge verzweigen bzw. bündeln Alternativen. Guards bestimmen zulässige Zweige. Fork startet parallele Wege, Join führt sie synchronisiert zusammen. Swimlanes ordnen Aktivitäten ihren Verantwortlichen zu.

## Karte: Zustände und Übergänge
quelle: SE1_VL04_Verhaltensdiagramme.pdf, Folien 16-25

Ein Zustand beschreibt eine über eine gewisse Zeit bestehende Eigenschaft. Ein Ereignis kann einen Wechsel auslösen. Ein Guard entscheidet bei Eintritt des Ereignisses über die Gültigkeit. Ein Übergang kann zusätzlich eine Aktion ausführen.

## Karte: Ereignisse und Zustandsverfeinerung
quelle: SE1_VL04_Verhaltensdiagramme.pdf, Folien 22-24, 27-29

Ereignisse sind etwa Nachrichten, Zeitabläufe oder Zustandsänderungen. Start und Ende markieren den Lebenszyklus. Oberzustände erlauben es, gemeinsame Übergänge zusammenzufassen und Unterzustände zu strukturieren.

## Karte: Sequenzdiagramm lesen
quelle: SE1_VL04_Verhaltensdiagramme.pdf, Folien 32-42

Eine Nachricht verbindet Lebenslinien entlang der Zeitachse von oben nach unten. Aktivierungsbalken zeigen Zeiten der Ausführung. Synchrone Aufrufe warten auf die Rückkehr, asynchrone Aufrufe lassen den Sender fortfahren. Erzeugung und Löschung begrenzen bei Bedarf die Lebenslinie.

## Karte: Verhaltensmodelle im Pflichtenheft
quelle: SE1_VL04_Verhaltensdiagramme.pdf, Folien 44-46

Das Pflichtenheft konkretisiert die Anforderungen für die Umsetzung. Es ergänzt etwa die Beschreibung von Oberfläche, fachlichen Abläufen und Verhalten.

## Ablauf: Zustandswechsel an einer Tür ablesen
nach: Zustände und Übergänge
quelle: SE1_VL04_Verhaltensdiagramme.pdf, Folien 16, 20

```json
{
  "id": "tuer-zustandswechsel",
  "visual": {
    "kind": "graph",
    "directed": true,
    "nodes": [
      { "id": "zu", "label": "Z", "x": 22, "y": 10, "note": "geschlossen" },
      { "id": "offen", "label": "O", "x": 48, "y": 43, "note": "offen" },
      { "id": "ab", "label": "A", "x": 77, "y": 10, "note": "abgesperrt" }
    ],
    "edges": [
      { "to": "offen", "label": "öffnen", "from": "zu" },
      { "to": "zu", "from": "offen" },
      { "to": "ab", "label": "verriegeln", "from": "zu" },
      { "to": "zu", "from": "ab" }
    ]
  },
  "steps": [
    {
      "title": "Geschlossene Tür öffnen",
      "text": "Aus „geschlossen“ führt das Ereignis Öffnen zu „offen“. Schließen führt zurück.",
      "highlights": [
        { "kind": "graph-edge", "from": "zu", "to": "offen", "role": "active" },
        { "kind": "graph-edge", "from": "offen", "to": "zu", "role": "active" }
      ]
    },
    {
      "title": "Geschlossene Tür verriegeln",
      "text": "Das Ereignis Verriegeln führt von „geschlossen“ nach „abgesperrt“.",
      "highlights": [
        { "kind": "graph-edge", "from": "zu", "to": "ab", "role": "active" },
        { "kind": "graph-node", "node": "ab", "role": "active" }
      ]
    },
    {
      "title": "Erst entriegeln, dann öffnen",
      "text": "Die abgesperrte Tür wechselt beim Entriegeln zurück nach „geschlossen“. Erst von dort kann sie geöffnet werden.",
      "highlights": [
        { "kind": "graph-edge", "from": "ab", "to": "zu", "role": "active" },
        { "kind": "graph-edge", "from": "zu", "to": "offen", "role": "active" },
        { "kind": "graph-node", "node": "offen", "role": "target" }
      ]
    }
  ]
}
```

## Frage: Worin unterscheidet sich Decision von Fork?
id: decision-fork
quelle: SE1_VL04_Verhaltensdiagramme.pdf, Folien 7-9

Decision steht für einen alternativen Zweig anhand der Guards. Fork startet parallele Kontrollflüsse.

## Frage: Was spezifizieren Ereignis, Guard und Aktion an einem Übergang?
id: zustandswechsel
quelle: SE1_VL04_Verhaltensdiagramme.pdf, Folien 20, 24-25

Das Ereignis löst aus, der Guard prüft die Bedingung, die Aktion beschreibt die dabei auszuführende Wirkung.

## Frage: Wie erkennt man in einem Sequenzdiagramm die zeitliche Reihenfolge?
id: sequenzdiagramm
quelle: SE1_VL04_Verhaltensdiagramme.pdf, Folien 34-39

Die Positionen der Nachrichten auf den Lebenslinien werden von oben nach unten gelesen.

## Aufgabe: Zustände eines Schließfachs
id: zustandsmodell-entwerfen
quelle: SE1_VL04_Verhaltensdiagramme.pdf, Folien 16, 20, 24

Ein Schließfach kann offen, geschlossen oder verriegelt sein. Es lässt sich im geschlossenen Zustand nur mit gültigem Code verriegeln. Nach dem Entriegeln ist es wieder geschlossen. Zeichne die Zustände und zulässigen Übergänge mit Ereignissen und Guard.
