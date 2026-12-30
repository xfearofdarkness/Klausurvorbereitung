---
id: er-modell
title: Entity-Relationship-Modell
icon: 🧩
---

## Karte: Datenbankentwurf und Miniwelt
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 5, 7

Ein Datenbankentwurf bildet einen relevanten Ausschnitt der realen Welt ab und beschreibt dessen logische Datenstruktur. Klassifikation fasst gleichartige Objekte zusammen, Aggregation verbindet Teilobjekte zu einem Ganzen. Generalisierung und Spezialisierung beschreiben Teilmengenbeziehungen mit Vererbung.

## Karte: Entities, Beziehungen und Attribute
tag: def
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 10-12, 16, 18

Eine Entity steht für ein konkretes oder abstraktes Objekt. Gleichartige Entities bilden eine Entity-Menge. Eine Relationship verbindet Entities, etwa einen Studierenden mit einer Vorlesung. Attribute beschreiben Eigenschaften von Entities oder Beziehungen. Ihre Domänen bestimmen, welche Werte zulässig sind.

## Karte: Attributarten und NULL
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 12-13

Ein zusammengesetztes Attribut besteht aus Teilattributen, etwa die Anschrift aus Straße, Ort und Postleitzahl. Ein mehrwertiges Attribut kann mehrere Werte annehmen. NULL steht für einen unbekannten oder nicht möglichen Wert.

## Karte: Schlüsselkandidat und Primärschlüssel
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 14-15

Ein Schlüsselkandidat ist eine minimale Attributmenge, die jedes Entity eindeutig identifiziert. Schlüsselattribute haben keine NULL-Werte. Einer der Kandidaten wird als Primärschlüssel ausgewählt und im ER-Diagramm durch Unterstreichung gekennzeichnet.

## Karte: Kardinalität und Stelligkeit
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 19, 21-26

Binäre Abbildungstypen wie 1:1, 1:n und n:m geben jeweils die maximale Beteiligung an. Eine rekursive Beziehung verbindet Entities derselben Entity-Menge. Bei einer mehrstelligen Beziehung gibt der Abbildungstyp für eine Seite an, wie viele Entities zu einer festen Kombination der übrigen Seiten gehören können.

## Karte: Min-Max-Notation
tag: beispiel
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 27-28

Ein Paar aus Minimum und Maximum beschreibt, wie oft eine Entität an einer Beziehung teilnimmt. Im Folienbeispiel hat eine Partei mindestens sieben Mitglieder, während eine Person in keiner oder höchstens einer Partei Mitglied ist.

## Frage: Wodurch unterscheidet sich eine Entity von einer Entity-Menge?
id: entity-menge
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 10-12

Die Entity steht für ein einzelnes Objekt. Eine Entity-Menge fasst gleichartige Objekte mit gemeinsamen Eigenschaften zusammen.

## Frage: Was legt die Domäne eines Attributs fest?
id: domaene
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 12-13

Sie legt die zulässigen Attributwerte fest.

## Frage: Welche Bedingungen muss ein Schlüsselkandidat erfüllen?
id: schluesselkandidat
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 14-15

Seine Werte identifizieren alle Entities eindeutig. Keine echte Teilmenge erfüllt die Eindeutigkeit. Schlüsselattribute haben keine NULL-Werte.

## Frage: Kann eine Relationship-Menge selbst Attribute haben?
id: beziehungsattribut
quelle: Kap1-Entity-Relationship-Modell.pdf, Folie 18

Ja, zum Beispiel Datum und Note bei einer Prüfung zwischen einer Lehrperson und einem Studierenden.

## Frage: Welche zusätzliche Information liefert die Min-Max-Notation gegenüber 1:n?
id: min-max
quelle: Kap1-Entity-Relationship-Modell.pdf, Folien 21, 27-28

Sie erfasst pro Seite auch die Mindestanzahl der Beziehungsinstanzen.

## Aufgabe: ER-Entwurf für ein Kursprogramm
id: er-entwurf-kurse
quelle: Aufgaben_Kap1.pdf, Aufgabe 3

Ein Weiterbildungszentrum organisiert Kurse. Jeder Kurs hat eine eindeutige Kursnummer, einen Titel und genau eine Lehrperson. Lehrpersonen sind durch Personalnummer und Namen erfasst und können mehrere Kurse leiten. Lernende mit eindeutiger Mitgliedsnummer können mehrere Kurse belegen. Jede Belegung hat ein Anmeldedatum. Entwirf die Entity-Mengen, Beziehungen, Attribute, Primärschlüssel und Kardinalitäten.
