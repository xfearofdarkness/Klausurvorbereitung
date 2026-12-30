---
id: transaktionen
title: Transaktionen, ACID und Mehrbenutzerbetrieb
icon: 🔒
---

## Karte: Warum ein DBMS statt einzelner Dateien?
quelle: Kap4-DBS-und-Transaktionen.pdf, Folien 4-12

Bei getrennten Dateien erschweren Redundanz, abweichende Datenstände und programmspezifische Datenformate die gemeinsame Arbeit. Das DBMS bietet zentrale Kontrolle, Zugriffsschutz, Datenmodell und Anfragesprache sowie Unterstützung für Mehrbenutzerbetrieb.

## Karte: Schema, Instanz und Unabhängigkeit
quelle: Kap4-DBS-und-Transaktionen.pdf, Folien 15-18

Das Schema beschreibt die Struktur, die Instanz ist der aktuelle Datenbestand. Physische Datenunabhängigkeit schützt das konzeptionelle Schema vor Änderungen der internen Speicherung. Logische Datenunabhängigkeit schützt Anwendungssichten vor Änderungen des konzeptionellen Schemas.

## Karte: ACID als Prüfraster
quelle: Kap4-DBS-und-Transaktionen.pdf, Folien 19-21

Atomarität macht aus mehreren Operationen eine Einheit. Konsistenz bedeutet, dass gültige Zustände in gültige Zustände überführt werden. Isolation betrifft die Trennung konkurrierender Transaktionen. Dauerhaftigkeit schützt erfolgreich abgeschlossene Änderungen vor Verlust.

<table>
  <thead>
    <tr><th scope="col">Eigenschaft</th><th scope="col">Prüffrage beim Überweisen</th></tr>
  </thead>
  <tbody>
    <tr><td>Atomarität</td><td>Werden Abbuchung und Gutschrift als Einheit ausgeführt?</td></tr>
    <tr><td>Konsistenz</td><td>Bleiben die Integritätsregeln erfüllt?</td></tr>
    <tr><td>Isolation</td><td>Wie werden konkurrierende Vorgänge getrennt?</td></tr>
    <tr><td>Dauerhaftigkeit</td><td>Bleibt die bestätigte Buchung nach einem Ausfall erhalten?</td></tr>
  </tbody>
</table>

## Karte: Transaktion abschließen oder zurückrollen
quelle: Kap4-DBS-und-Transaktionen.pdf, Folien 19-20

Der Abschluss bestätigt die gesamte Transaktion. Bei einem Abbruch werden unvollständige Änderungen zurückgesetzt. So bleibt im Überweisungsbeispiel die Abbuchung mit der Gutschrift gekoppelt.

## Karte: Nutzer, OLTP und OLAP
quelle: Kap4-DBS-und-Transaktionen.pdf, Folien 22-25, 28

Neben Endnutzenden arbeiten Anwendungsentwicklung und Administration mit dem DBMS. OLTP verarbeitet viele kurze operative Transaktionen. OLAP nutzt umfangreiche Bestände für Analyse und aggregierte Abfragen.

## Karte: Integritätsregeln, Protokoll und Wiederherstellung
quelle: Kap4-DBS-und-Transaktionen.pdf, Folien 20-21

Die logische Integrität umfasst etwa zulässige Attributwerte. Für Fehlerfälle nennt die Vorlesung Änderungsprotokolle und Wiederherstellungsverfahren. Sperren sind ein Mechanismus zur Synchronisierung paralleler Zugriffe.

## Ablauf: Eine Überweisung als Transaktion verfolgen
nach: Transaktion abschließen oder zurückrollen
quelle: Kap4-DBS-und-Transaktionen.pdf, Folien 19-21

```json
{
  "id": "ueberweisung-atomar",
  "intro": "B überweist 100 € an A.",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "Konten im Überweisungsbeispiel",
        "layout": "table",
        "values": [
          [
            70,
            400
          ]
        ],
        "rowLabels": [
          "Stand"
        ],
        "colLabels": [
          "A",
          "B"
        ]
      }
    ]
  },
  "steps": [
    {
      "title": "Transaktion beginnen",
      "text": "Vor der Überweisung stehen 70 € auf A und 400 € auf B.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 0, "role": "target" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 1, "role": "target" }
      ]
    },
    {
      "title": "Gutschrift vormerken",
      "text": "Die Gutschrift verändert den Zwischenstand von A. Die Transaktion ist noch nicht abgeschlossen.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 0, "role": "target" }
      ],
      "values": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 0, "value": 170 }
      ]
    },
    {
      "title": "Abbuchung und Abschluss",
      "text": "Nach der Abbuchung von 100 € bei B sind 170 € auf A und 300 € auf B. Commit schließt die ganze Überweisung ab.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 0, "role": "result" },
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 1, "role": "result" }
      ],
      "values": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 1, "value": 300 }
      ]
    }
  ]
}
```

## Frage: Wie unterscheiden sich Schema und Instanz?
id: schema-instanz
quelle: Kap4-DBS-und-Transaktionen.pdf, Folien 15-18

Das Schema beschreibt die Struktur. Die Instanz enthält die aktuellen Daten entsprechend dieser Struktur.

## Frage: Wofür stehen die Buchstaben in ACID?
id: acid
quelle: Kap4-DBS-und-Transaktionen.pdf, Folie 19

Atomicity, Consistency, Isolation und Durability.

## Frage: Was ist der Unterschied zwischen OLTP und OLAP?
id: oltp-olap
quelle: Kap4-DBS-und-Transaktionen.pdf, Folien 24-25

OLTP bearbeitet operative Transaktionen, OLAP dient analytischen Auswertungen.

## Aufgabe: Eine Buchung atomar ausführen
id: buchung-zuruecksetzen
quelle: Kap4-DBS-und-Transaktionen.pdf, Folien 19-21

Ein Buchungssystem reduziert verfügbare Plätze und speichert anschließend eine Reservierung. Der zweite Schritt scheitert. Beschreibe, welchen Zustand das System herstellen muss und welche ACID-Eigenschaft unmittelbar betroffen ist.
