---
id: klassendiagramme
title: UML-Klassen- und Paketdiagramme
icon: 🧱
---

## Karte: Statische Sicht
quelle: SE1_VL03_Klassendiagramme.pdf, Folien 9-14

Ein Klassendiagramm zeigt Klassen, ihre Eigenschaften und ihre Beziehungen. Eine Klasse ist eine Beschreibung gleichartiger Objekte. Ein konkretes Objekt ist eine Instanz. Die Makroebene zeigt Zusammenhänge zwischen Klassen, die Mikroebene beschreibt ihr Inneres.

## Karte: Assoziation und Multiplizität
quelle: SE1_VL03_Klassendiagramme.pdf, Folien 15-17

Eine Assoziation beschreibt zulässige Beziehungen zwischen Objekten zweier Klassen. Rollen und Leserichtung unterstützen ihre Interpretation. Das Intervall am Gegenende gibt an, mit wie vielen Objekten dieses Typs ein Objekt verbunden sein kann.

## Karte: Teil-Ganzes-Beziehungen und Vererbung
quelle: SE1_VL03_Klassendiagramme.pdf, Folien 18-21

Aggregation bezeichnet „besteht aus“. Komposition bindet die Existenz der Teile an das Kompositum, das ihre Erstellung und Löschung verantwortet. Vererbung bildet einen Spezialfall einer allgemeineren Klasse ab.

<table>
  <thead>
    <tr><th scope="col">Beziehung</th><th scope="col">Beispiel</th><th scope="col">Folge</th></tr>
  </thead>
  <tbody>
    <tr><td>Aggregation</td><td>Vorlesung und Studierende</td><td>Studierende haben eine eigene Lebensdauer</td></tr>
    <tr><td>Komposition</td><td>Vorlesung und Vorlesungstermin</td><td>Beim Löschen des Ganzen entfallen seine Teile</td></tr>
    <tr><td>Vererbung</td><td>Lehrveranstaltung und Vorlesung</td><td>Vorlesung ist eine spezialisierte Lehrveranstaltung</td></tr>
  </tbody>
</table>

## Karte: Attribute und Operationen
quelle: SE1_VL03_Klassendiagramme.pdf, Folien 24-30

Attribute beschreiben Daten, Operationen Aufgaben einer Instanz. Zu Attributen können Typ und Anfangswert gehören, zu Operationen Parameter und Rückgabetyp. Klassenattribute und Klassenoperationen gehören auf Klassenebene und werden unterstrichen.

## Karte: Abstraktion und Schnittstellen
quelle: SE1_VL03_Klassendiagramme.pdf, Folien 32-33, 38-42

Abstrakte Klassen werden nicht direkt instanziiert. Abstrakte Operationen besitzen keine konkrete Implementierung. Eine Schnittstelle beschreibt eine nutzbare Menge von Operationen. Die Sichtbarkeit kennzeichnet, von wo aus Elemente aufrufbar sind.

## Karte: Pakete und Kopplung
quelle: SE1_VL03_Klassendiagramme.pdf, Folien 46-51

Ein Paket gruppiert Klassen und weitere Elemente. Import und Abhängigkeitsbeziehungen zeigen die Nutzung anderer Pakete. Eine Aufteilung sollte Klassen mit Bezug zusammenfassen und Abhängigkeiten über Paketgrenzen begrenzen.

## Frage: Was besagt die Multiplizität an einem Assoziationsende?
id: multiplizitaet
quelle: SE1_VL03_Klassendiagramme.pdf, Folie 17

Wie viele Objekte an diesem Ende zu genau einem Objekt am anderen Ende gehören dürfen.

## Frage: Wie unterscheidet sich Komposition von Aggregation?
id: aggregation-komposition
quelle: SE1_VL03_Klassendiagramme.pdf, Folien 18-20

Das Kompositum verantwortet die Lebensdauer seiner Teile. Beim Löschen des Kompositums entfallen seine Komponenten.

## Frage: Welche Einschränkung gilt für eine abstrakte Klasse?
id: abstrakte-klasse
quelle: SE1_VL03_Klassendiagramme.pdf, Folien 32-33

Es wird keine direkte Instanz der abstrakten Klasse erzeugt.

## Aufgabe: Klassenstruktur entwerfen
id: klassenstruktur
quelle: SE1_VL03_Klassendiagramme.pdf, Folien 14-21, 24-30

Ein Institut verwaltet Seminare mit Titel und Datum. Ein Seminar verfügt über mindestens zwei Teilnehmende. Eine Person kann an beliebig vielen Seminaren teilnehmen. Ein Seminar besitzt mehrere Termine, die mit dem Seminar gelöscht werden. Zeichne Klassen, passende Beziehungen und Multiplizitäten.
