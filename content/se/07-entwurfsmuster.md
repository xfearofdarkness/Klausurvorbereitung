---
id: entwurfsmuster
title: Struktur-, Erzeugungs- und Verhaltensmuster
icon: 🧩
---

## Karte: Adapter für vorhandene Schnittstellen
quelle: SE1_VL07_Entwurfsmuster_02_complete.pdf, Folien 8-11

Der Client ruft die erwartete Ziel-Schnittstelle auf. Der Adapter übersetzt den Aufruf und die Daten für das vorhandene Objekt. Im Folienbeispiel verbindet er die Speiseplanabfrage für einen Tag mit einer Fremdschnittstelle, die nach Kalenderwoche arbeitet.

## Karte: Fassade und Decorator
quelle: SE1_VL07_Entwurfsmuster_02_complete.pdf, Folien 16-20

Die Fassade bündelt komplizierte Aufrufe eines Teilsystems hinter einem einfacheren Einstieg. Der Decorator hält dieselbe Schnittstelle wie die eingepackte Komponente und fügt Verhalten hinzu, etwa Caching oder Protokollierung.

## Karte: Composite für Teile und Ganzes
quelle: SE1_VL07_Entwurfsmuster_02_complete.pdf, Folien 24-25

Blätter und zusammengesetzte Elemente teilen eine Schnittstelle. Ein Composite kann Unterelemente enthalten und Aufrufe an diese weitergeben. Der Client behandelt deshalb einzelne Teile und Gruppen über denselben Vertrag.

## Karte: Singleton und Abstract Factory
quelle: SE1_VL07_Entwurfsmuster_02_complete.pdf, Folien 35-37, 40-42

Ein Singleton kontrolliert die Erzeugung einer Instanz und bietet globalen Zugriff. Das kann Abhängigkeiten verstecken und Tests erschweren. Eine Abstract Factory liefert zusammenpassende Produktfamilien hinter einer austauschbaren Erzeugungsschnittstelle.

## Karte: Observer und State
quelle: SE1_VL07_Entwurfsmuster_02_complete.pdf, Folien 45-49, 55-57, 62

Beim Observer meldet ein beobachtetes Objekt Änderungen an angemeldete Empfänger. Beim State delegiert ein Kontext an ein Objekt, das sein aktuelles zustandsabhängiges Verhalten enthält. Bei einem Wechsel übernimmt ein anderes Zustandsobjekt.

<table>
  <caption>Muster nach ihrem Entwurfsproblem</caption>
  <thead>
    <tr><th scope="col">Wenn das Problem lautet …</th><th scope="col">… passt</th></tr>
  </thead>
  <tbody>
    <tr><td>Vorhandene Schnittstelle übersetzen</td><td>Adapter</td></tr>
    <tr><td>Ein Teilsystem einfacher aufrufen</td><td>Fassade</td></tr>
    <tr><td>Eine Komponente flexibel erweitern</td><td>Decorator</td></tr>
    <tr><td>Teile und Gruppen gleich behandeln</td><td>Composite</td></tr>
    <tr><td>Passende Objektfamilien erzeugen</td><td>Abstract Factory</td></tr>
    <tr><td>Eine Instanz zentral bereitstellen</td><td>Singleton</td></tr>
    <tr><td>Abonnenten über Änderungen informieren</td><td>Observer</td></tr>
    <tr><td>Verhalten beim Zustandswechsel austauschen</td><td>State</td></tr>
  </tbody>
</table>

## Frage: Wann passen Adapter und Fassade?
id: adapter-fassade
quelle: SE1_VL07_Entwurfsmuster_02_complete.pdf, Folien 8-10, 16

Ein Adapter passt eine vorhandene an eine benötigte Schnittstelle an. Eine Fassade vereinfacht den Zugriff auf ein Teilsystem.

## Frage: Was bleibt beim Decorator und Composite für den Client gleich?
id: decorator-composite
quelle: SE1_VL07_Entwurfsmuster_02_complete.pdf, Folien 17, 24

Die gemeinsame Schnittstelle. Decorator umhüllt eine Komponente, Composite fasst mehrere Elemente unter derselben Schnittstelle zusammen.

## Frage: Welches Problem löst Observer, welches State?
id: observer-state
quelle: SE1_VL07_Entwurfsmuster_02_complete.pdf, Folien 45, 55

Observer verteilt Änderungsmitteilungen. State kapselt Verhalten, das sich mit dem Zustand des Kontexts ändert.

## Aufgabe: Drei Entwurfsprobleme zuordnen
id: muster-auswahl
quelle: SE1_VL07_Entwurfsmuster_02_complete.pdf, Folien 8-10, 17-20, 45-49

Ein Planer soll einen bestehenden Kalender mit fremder API einbinden, Abfragen optional puffern und mehrere Anzeigen nach Änderungen benachrichtigen. Wähle für jede Teilaufgabe ein Muster und benenne die Rollen.
