---
id: normalformen
title: Funktionale Abhängigkeiten und Normalformen
icon: 🧱
---

## Karte: Abhängigkeiten vor dem Zerlegen prüfen
quelle: Datenbanksysteme__2026_11_03__Vorlesung_05__Normalformen.pdf, Folien 3-8

A bestimmt B funktional, wenn für jeden Wert von A genau ein Wert von B feststeht. Volle Abhängigkeit von einem zusammengesetzten Schlüssel bedeutet, dass keiner seiner Teile allein genügt. Bei der transitiven Abhängigkeit bestimmt ein Zwischenattribut den Wert, etwa Studiengang → Regelstudienzeit.

## Karte: Schlüssel und ihre Gestaltung
quelle: Datenbanksysteme__2026_11_03__Vorlesung_05__Normalformen.pdf, Folien 9-14, 19-20

Schlüsselkandidaten identifizieren Tupel eindeutig. Zusammengesetzte Kandidaten verwenden mehrere Attribute. Ein sprechender Schlüssel trägt fachliche Information, ein künstlicher wird erzeugt. Ein verdeckter Schlüssel dient der internen Zuordnung.

## Karte: 1NF: ein atomarer Wert je Feld
quelle: Datenbanksysteme__2026_11_03__Vorlesung_05__Normalformen.pdf, Folien 22-28, 33-34

Sind in einer Zelle mehrere Studiengänge oder Noten zusammengefasst, werden die Einzelwerte in passende Tupel oder in eine eigene Relation übertragen. Die Folien zeigen außerdem, wie Messwerte als Spalten oder als Tupel aus Messung, Parameter und Wert gespeichert werden.

## Karte: 2NF: der ganze Schlüssel muss bestimmen
quelle: Datenbanksysteme__2026_11_03__Vorlesung_05__Normalformen.pdf, Folien 29-30, 35

Ausgehend von 1NF muss jedes Nicht-Schlüssel-Attribut vom gesamten Schlüssel abhängen. In der Notentabelle hängt eine Note vom Paar aus Matrikelnummer und Vorlesung ab. Der Studiengang hängt im gezeigten Teilbeispiel bereits von der Matrikelnummer ab und gehört deshalb zu den Studierendendaten.

## Karte: 3NF: den Umweg auflösen
quelle: Datenbanksysteme__2026_11_03__Vorlesung_05__Normalformen.pdf, Folien 31-32, 36

Ausgehend von 2NF werden transitive Abhängigkeiten von Nicht-Schlüssel-Attributen aufgelöst. Die Regelstudienzeit wird über den Studiengang bestimmt. Im Notenbeispiel bestimmt die Zahlennote die verbale Beschreibung, sodass diese separat der Note zugeordnet werden kann.

## Karte: Zweck und Abwägung
quelle: Datenbanksysteme__2026_11_03__Vorlesung_05__Normalformen.pdf, Folien 5, 37

Normalisierung soll unerwünschte Abhängigkeiten bei Änderungen vermeiden und ein erweiterbares Schema schaffen. Denormalisierung wird in der Vorlesung als bewusste Abwägung für den praktischen Betrieb angesprochen.

## Ablauf: Abhängigkeiten in einer Notentabelle entwirren
nach: 3NF: den Umweg auflösen
quelle: Datenbanksysteme__2026_11_03__Vorlesung_05__Normalformen.pdf, Folien 7-8, 29-32, 35-36

```json
{
  "id": "normalformen-abh",
  "visual": {
    "kind": "graph",
    "directed": true,
    "nodes": [
      { "id": "m", "label": "M", "x": 12, "y": 10, "note": "MatrNr" },
      { "id": "mv", "label": "K", "x": 69, "y": 10, "note": "MatrNr + Vorlesung" },
      { "id": "n", "label": "N", "x": 69, "y": 37, "note": "Note" },
      { "id": "s", "label": "S", "x": 12, "y": 37, "note": "Studiengang" },
      { "id": "r", "label": "R", "x": 12, "y": 65, "note": "Regelzeit" },
      { "id": "b", "label": "B", "x": 69, "y": 65, "note": "Beschreibung" }
    ],
    "edges": [
      { "to": "s", "from": "m" },
      { "to": "n", "from": "mv" },
      { "to": "r", "from": "s" },
      { "to": "b", "from": "n" }
    ]
  },
  "steps": [
    {
      "title": "Gesamtschlüssel erkennen",
      "text": "Im Notenbeispiel bestimmt erst das Paar aus Matrikelnummer und Vorlesung die Note.",
      "highlights": [
        { "kind": "graph-edge", "from": "mv", "to": "n", "role": "active" },
        { "kind": "graph-node", "node": "n", "role": "active" }
      ]
    },
    {
      "title": "Abhängigkeit vom Teilschlüssel abtrennen",
      "text": "Der Studiengang hängt im Teilbeispiel nur von der Matrikelnummer ab. Studierendendaten und Notendaten werden für 2NF auf getrennte Tabellen verteilt.",
      "highlights": [
        { "kind": "graph-edge", "from": "m", "to": "s", "role": "active" },
        { "kind": "graph-node", "node": "s", "role": "target" }
      ]
    },
    {
      "title": "Transitive Wege auflösen",
      "text": "Regelzeit gehört zum Studiengang, die Notenbeschreibung zur Zahlennote. Für 3NF werden diese Zuordnungen separat modelliert.",
      "highlights": [
        { "kind": "graph-edge", "from": "s", "to": "r", "role": "done" },
        { "kind": "graph-edge", "from": "n", "to": "b", "role": "done" },
        { "kind": "graph-node", "node": "r", "role": "target" },
        { "kind": "graph-node", "node": "b", "role": "target" }
      ]
    }
  ]
}
```

## Frage: Was bedeutet volle funktionale Abhängigkeit von einem zusammengesetzten Schlüssel?
id: volle-abhaengigkeit
quelle: Datenbanksysteme__2026_11_03__Vorlesung_05__Normalformen.pdf, Folien 6-7

Der ganze Schlüssel bestimmt das Attribut. Kein aus einem echten Teil des Schlüssels bestehender Attributsatz bestimmt es allein.

## Frage: Worauf prüft man bei 1NF, 2NF und 3NF?
id: normalformen-abgrenzen
quelle: Datenbanksysteme__2026_11_03__Vorlesung_05__Normalformen.pdf, Folien 22, 29, 31

Auf atomare Werte, auf vollständige Abhängigkeit der Nicht-Schlüssel-Attribute vom Schlüssel und auf transitive Abhängigkeiten.

## Frage: Warum verletzt eine neben der Note gespeicherte Notenbeschreibung im Folienbeispiel die 3NF?
id: transitiv-beispiel
quelle: Datenbanksysteme__2026_11_03__Vorlesung_05__Normalformen.pdf, Folien 31-32

Die Beschreibung ist durch die Note bestimmt. Sie hängt dadurch über ein Zwischenattribut vom zusammengesetzten Schlüssel ab.

## Aufgabe: Eine Ergebnistabelle normalisieren
id: notentabelle-zerlegen
quelle: Datenbanksysteme__2026_11_03__Vorlesung_05__Normalformen.pdf, Folien 6-8, 22, 29-32

Gegeben ist RESULTAT(TeilnehmerNr, KursNr, Name, Kursname, Ergebnis, Ergebnisstufe). Der Schlüssel ist aus TeilnehmerNr und KursNr zusammengesetzt. TeilnehmerNr bestimmt Name, KursNr bestimmt Kursname, das Schlüsselpaar bestimmt Ergebnis, und Ergebnis bestimmt Ergebnisstufe. Zerlege die Tabelle bis zur 3NF und gib die Schlüssel an.
