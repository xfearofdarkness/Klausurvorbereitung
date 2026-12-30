---
id: relationales-modell
title: Relationales Modell und SQL
icon: 🗃️
---

## Karte: Schema, Relation und Tupel
tag: def
quelle: Kap2-RelationalesModell.pdf, Folien 4-5

Ein Schema besteht aus dem Relationsnamen und den Attributen. Die zugehörige Relation ist eine Menge von Tupeln mit atomaren Attributwerten. Der Grad ist die Anzahl der Attribute, die Kardinalität die Anzahl der Tupel. Zeilen und benannte Spalten haben keine fachlich relevante Reihenfolge.

## Karte: Entity-Integrität
quelle: Kap2-RelationalesModell.pdf, Folien 7-8, 18

Der Primärschlüssel ist ein ausgewählter minimaler Schlüsselkandidat. Seine Werte identifizieren jedes Tupel eindeutig. Kein Primärschlüsselattribut darf NULL sein.

## Karte: Fremdschlüssel und referentielle Integrität
quelle: Kap2-RelationalesModell.pdf, Folien 9, 18

Ein Fremdschlüssel verweist auf den Primärschlüssel einer anderen oder derselben Relation und verwendet dessen Wertebereich. Zu einem Fremdschlüsselwert ungleich NULL muss es ein passendes Tupel in der Zielrelation geben. Ein Fremdschlüssel kann aus mehreren Attributen bestehen.

## Karte: Datendefinition mit SQL
quelle: Kap2-RelationalesModell.pdf, Folien 12-14

Mit <code>CREATE TABLE</code> werden Tabellenname, Attribute und Datentypen festgelegt. Weitere Angaben beschreiben Integritätsbedingungen, etwa <code>NOT NULL</code>, <code>UNIQUE</code>, <code>PRIMARY KEY</code>, <code>FOREIGN KEY</code> oder <code>CHECK</code>.

## Karte: Tupel ändern
quelle: Kap2-RelationalesModell.pdf, Folien 15-17

<code>INSERT</code> fügt Tupel ein, <code>DELETE</code> löscht und <code>UPDATE</code> ändert sie. Bei Lösch- und Änderungsoperationen gibt eine <code>WHERE</code>-Bedingung an, welche Tupel betroffen sind.

## Karte: Referentielle Aktionen
quelle: Kap2-RelationalesModell.pdf, Folien 19-20

<code>ON DELETE</code> und <code>ON UPDATE</code> regeln Folgen für referenzierende Tupel. <code>NO ACTION</code> kann die Operation bei bestehenden Verweisen zurückweisen. <code>CASCADE</code> gibt die Operation weiter. <code>SET NULL</code> und <code>SET DEFAULT</code> setzen den Fremdschlüssel auf NULL bzw. den Standardwert.

## Ablauf: Fremdschlüssel in zwei Tabellen verfolgen
nach: Fremdschlüssel und referentielle Integrität
quelle: Kap2-RelationalesModell.pdf, Folien 5-6, 9

```json
{
  "id": "fremdschluessel-fnr",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "student",
        "label": "STUDENT · Ausschnitt",
        "layout": "table",
        "colLabels": [
          "MatrikelNr",
          "Name",
          "FNR"
        ],
        "values": [
          [
            20201111,
            "Schneider",
            4
          ],
          [
            20203333,
            "Müller",
            5
          ]
        ]
      },
      {
        "id": "fachbereich",
        "label": "FACHBEREICH · Ausschnitt",
        "layout": "table",
        "colLabels": [
          "FNR",
          "Name"
        ],
        "values": [
          [
            4,
            "Design"
          ],
          [
            5,
            "Informatik und Sprachen"
          ]
        ]
      }
    ]
  },
  "steps": [
    {
      "title": "Im Studierendentupel starten",
      "text": "MatrikelNr identifiziert den Studierenden. Für die Zuordnung zum Fachbereich lies FNR.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "student", "row": 0, "col": 2, "role": "target" }
      ]
    },
    {
      "title": "Auf der anderen Seite nachsehen",
      "text": "Die FNR 4 verweist auf den Eintrag mit demselben Primärschlüssel in FACHBEREICH.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "student", "row": 0, "col": 2, "role": "target" },
        { "kind": "matrix-cell", "matrix": "fachbereich", "row": 0, "col": 0, "role": "compare" }
      ]
    },
    {
      "title": "Zuordnung ablesen",
      "text": "Schneider ist dadurch dem Fachbereich Design zugeordnet.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "fachbereich", "row": 0, "col": 1, "role": "result" }
      ]
    }
  ]
}
```

## Frage: Was zählen Grad und Kardinalität einer Relation?
id: grad-kardinalitaet
quelle: Kap2-RelationalesModell.pdf, Folie 4

Der Grad zählt die Attribute, die Kardinalität zählt die Tupel.

## Frage: Was verlangt die Entity-Integrität vom Primärschlüssel?
id: primaerschluesselbedingung
quelle: Kap2-RelationalesModell.pdf, Folie 18

Er ist eindeutig und minimal. Kein Schlüsselattribut enthält NULL.

## Frage: Was verlangt die referentielle Integrität für einen Fremdschlüsselwert ungleich NULL?
id: referentielle-integritaet
quelle: Kap2-RelationalesModell.pdf, Folien 9, 18

Ein Tupel mit passendem Primärschlüsselwert muss in der referenzierten Relation vorhanden sein.

## Frage: Was bedeutet <code>ON DELETE CASCADE</code>?
id: cascade
quelle: Kap2-RelationalesModell.pdf, Folie 20

Das Löschen eines referenzierten Tupels wird auf die zugehörigen referenzierenden Tupel weitergegeben.

## Frage: Welche Grundangaben stehen in <code>CREATE TABLE</code>?
id: create-table
quelle: Kap2-RelationalesModell.pdf, Folie 13

Tabellenname sowie die Attributnamen und Datentypen. Hinzukommen können Integritätsbedingungen.

## Aufgabe: Löschkaskade nachvollziehen
id: loeschkaskade
quelle: Aufgaben_Kap2.pdf, Aufgabe 2

<code>Kurs(KursNr)</code> enthält die Nummern 10 und 20. <code>Termin(TerminNr, KursNr)</code> enthält (1, 10), (2, 20) und (3, 10). <code>Teilnahme(TerminNr, MitgliedNr)</code> enthält (1, 41), (2, 41) und (3, 42). Der Fremdschlüssel von Termin auf Kurs und der von Teilnahme auf Termin verwenden jeweils <code>ON DELETE CASCADE</code>. Welche Tupel bleiben nach dem Löschen von Kurs 10 in den drei Tabellen?
