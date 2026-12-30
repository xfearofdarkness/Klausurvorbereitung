---
id: kombinatorik
title: Kombinatorik
icon: 🔢
---

## Karte: Urnenmodell
quelle: Stochastik - Kapitel 4 - Elemente der Kombinatorik.pdf, Folien 63, 70, 85

Aus \(n\) unterscheidbaren Kugeln werden \(k\) gezogen. Zwei Fragen bestimmen die Zählweise. Ist die Reihenfolge wichtig? Werden die Kugeln zurückgelegt? Eine Anordnung aller Elemente einer Grundmenge heißt Permutation, eine ungeordnete Auswahl heißt Kombination.

## Karte: Geordnet ohne Wiederholung
tag: formel
quelle: Stochastik - Kapitel 4 - Elemente der Kombinatorik.pdf, Folien 73, 80

Nach der Multiplikationsregel werden die Möglichkeiten je Platz multipliziert. Beim Ziehen ohne Zurücklegen sinkt die Zahl je Platz um eins. Für \(k\le n\) gibt es \(\frac{n!}{(n-k)!}\) geordnete Auswahlen, bei \(k=n\) also \(n!\).

## Karte: Geordnet mit Wiederholung
tag: formel
quelle: Stochastik - Kapitel 4 - Elemente der Kombinatorik.pdf, Folie 84

Beim Ziehen mit Zurücklegen gibt es für jeden der \(k\) Plätze wieder \(n\) Möglichkeiten. Insgesamt sind es \(n^k\) Folgen.

## Karte: Ungeordnete Auswahl
tag: formel
quelle: Stochastik - Kapitel 4 - Elemente der Kombinatorik.pdf, Folien 89, 95-96

Ohne Wiederholung werden je \(k!\) Anordnungen zur selben Auswahl zusammengefasst. Das ergibt \(\binom nk=\frac{n!}{k!\cdot(n-k)!}\). Mit Wiederholung sind es \(\binom{n+k-1}{k}\).

## Karte: Multinomialkoeffizient
tag: formel
quelle: Stochastik - Kapitel 4 - Elemente der Kombinatorik.pdf, Folie 98

Sind die Größen von \(s\) disjunkten Teilmengen vorgegeben und gilt \(k_1+\dots+k_s=n\), zählt \(\binom{n}{k_1,\dots,k_s}=\frac{n!}{k_1!\cdot\ldots\cdot k_s!}\) die Verteilungen. Die Folie illustriert das mit einer Skatverteilung.

## Ablauf: Das passende Ziehmodell erkennen
nach: Urnenmodell
quelle: Stochastik - Kapitel 4 - Elemente der Kombinatorik.pdf, Folien 63-64, 74, 99, 101

```json
{
  "id": "ziehmodell-waehlen",
  "visual": {
    "kind": "matrix",
    "matrices": [
      {
        "id": "beispiel",
        "label": "Anzahl der Auswahlen",
        "layout": "table",
        "values": [
          [
            "nᵏ",
            "C(n+k−1, k)"
          ],
          [
            "n! / (n−k)!",
            "C(n, k)"
          ]
        ],
        "rowLabels": [
          "mit Zurücklegen",
          "ohne Zurücklegen"
        ],
        "colLabels": [
          "geordnet",
          "ungeordnet"
        ]
      }
    ]
  },
  "steps": [
    {
      "title": "Zuerst die Reihenfolge klären",
      "text": "Beim mehrfachen Würfeln kann jede Stelle einzeln erfasst werden. Das Folienmodell zieht geordnet und legt die Kugel zurück.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 0, "col": 0, "role": "target" }
      ]
    },
    {
      "title": "Wiederholung klären",
      "text": "Bei einer Arbeitsgruppe sitzen dieselben Personen zusammen, unabhängig von der Reihenfolge der Auswahl. Eine Person wird höchstens einmal gewählt.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 1, "role": "target" }
      ]
    },
    {
      "title": "Passende Formel ablesen",
      "text": "Für 4 Personen aus 9 passt der Binomialkoeffizient \\(\\binom94\\). Das Zeichen C in der Tabelle steht für diesen Kombinationstyp.",
      "highlights": [
        { "kind": "matrix-cell", "matrix": "beispiel", "row": 1, "col": 1, "role": "result" }
      ]
    }
  ]
}
```

## Frage: Welche beiden Entscheidungen bestimmen das kombinatorische Urnenmodell?
id: urnenmodell-fragen
quelle: Stochastik - Kapitel 4 - Elemente der Kombinatorik.pdf, Folien 63, 99

Ob die Ziehreihenfolge zählt und ob mit Zurücklegen gezogen wird.

## Frage: Wie viele geordnete Auswahlen von \(k\le n\) Elementen gibt es ohne Wiederholung?
id: geordnet-ohne
quelle: Stochastik - Kapitel 4 - Elemente der Kombinatorik.pdf, Folie 80

\(\frac{n!}{(n-k)!}\).

## Frage: Wie viele Folgen der Länge \(k\) sind mit \(n\) möglichen Zeichen und Wiederholung möglich?
id: geordnet-mit
quelle: Stochastik - Kapitel 4 - Elemente der Kombinatorik.pdf, Folie 84

\(n^k\).

## Frage: Welche Anzahlen gelten bei ungeordneter Auswahl mit und ohne Wiederholung?
id: ungeordnete-formeln
quelle: Stochastik - Kapitel 4 - Elemente der Kombinatorik.pdf, Folien 89, 95-96

Mit Wiederholung \(\binom{n+k-1}{k}\), ohne Wiederholung \(\binom nk\).

## Frage: Welcher Ausdruck zählt Verteilungen auf disjunkte Teilmengen vorgegebener Größen?
id: multinomialkoeffizient
quelle: Stochastik - Kapitel 4 - Elemente der Kombinatorik.pdf, Folie 98

\(\frac{n!}{k_1!\cdot\ldots\cdot k_s!}\), wobei \(k_1+\dots+k_s=n\).

## Aufgabe: Zeichenfolgen zählen
id: zugangscodes
quelle: Stochastik - Übungsserie 02 - Aufgaben.pdf, Aufgabe 2.2

Ein sechsstelliger Zugangscode verwendet die Ziffern 2 bis 8 und zwölf festgelegte Kleinbuchstaben. Wiederholungen sind erlaubt. Wie viele verschiedene Codes lassen sich bilden?

## Aufgabe: Gruppenwahl
id: gruppenwahl
quelle: Stochastik - Kapitel 4 - Elemente der Kombinatorik.pdf, Folie 101

Aus zwölf Personen soll eine Arbeitsgruppe aus fünf Personen ohne feste Rollen gebildet werden. Wie viele Gruppen sind möglich?
