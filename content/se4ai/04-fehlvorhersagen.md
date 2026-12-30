---
id: fehlvorhersagen
title: Fehlvorhersagen abmildern
icon: 🛟
---

## Karte: Menschen an Entscheidungen beteiligen
quelle: 04_05_mistakes.pdf, Folien 16, 24

Bei einer Bestätigungsanfrage schlägt die Software eine Aktion vor und wartet auf Freigabe. Bei der Informationsanreicherung liefert sie Hinweise, während der Mensch selbst festlegt, welche Aktion folgt. Die Rückmeldung nach einer Aktion ist eine nachträgliche Beanstandung.

## Karte: Rückgängig machbare Aktionen
quelle: 04_05_mistakes.pdf, Folien 26, 30

Automatisierte Aktionen können so entworfen werden, dass der frühere Zustand wiederhergestellt werden kann. Eine nachträgliche Reparatur kann eine Folge beheben, obwohl sie den vorherigen Zustand nicht wiederherstellt.

## Karte: Leitplanken
quelle: 04_05_mistakes.pdf, Folien 32, 38

Eine Leitplanke begrenzt jede Ausgabe oder Aktion vor ihrer Ausführung nach derselben Regel, etwa durch eine zulässige Obergrenze. Dafür muss ein konkreter Vorhersagefehler nicht vorab erkannt werden.

## Karte: Fehler erkennen und reagieren
quelle: 04_05_mistakes.pdf, Folien 40-42, 46

Ein unabhängiger Mechanismus wie ein Monitor kann Abweichungen erkennen. Das System braucht zusätzlich eine Reaktion darauf. Bei Graceful Degradation wechselt es nach Erkennung eines Fehlers in einen sicheren Modus mit reduzierter Funktionalität oder Leistung.

## Karte: Redundanz und Isolation
quelle: 04_05_mistakes.pdf, Folien 24, 27, 34, 49, 53, 61

Redundante Komponenten unterstützen Erkennung und Reaktion. Ein Hot Standby übernimmt beim Ausfall, bei Voting zählt die Mehrheit. Abhängigkeit der redundanten Komponenten begrenzt den Nutzen. Isolation soll verhindern, dass sich Fehler von weniger kritischen Komponenten auf kritische Teile ausbreiten.

<table>
  <caption>Maßnahmen entlang der Fehlerkette</caption>
  <thead>
    <tr><th scope="col">Ansatz</th><th scope="col">Wo er eingreift</th><th scope="col">Folienbeispiel</th></tr>
  </thead>
  <tbody>
    <tr><td>Freigabe</td><td>Vor der Ausführung</td><td>Bestätigung einer vorgeschlagenen Aktion</td></tr>
    <tr><td>Rückgängig</td><td>Nach einer Aktion</td><td>Thermostateinstellung überschreiben</td></tr>
    <tr><td>Leitplanke</td><td>An der Ausgabe</td><td>Toaster mit maximaler Laufzeit und zusätzlichem Wärmesensor</td></tr>
    <tr><td>Redundanz</td><td>Bei Erkennung oder Reaktion</td><td>Hot Standby oder Mehrheitsentscheidung</td></tr>
    <tr><td>Isolation</td><td>Zwischen Komponenten</td><td>Weniger kritische Komponenten von kritischen entkoppeln</td></tr>
  </tbody>
</table>

## Frage: Wie unterscheiden sich Bestätigungsanfrage und Informationsanreicherung?
id: bestaetigen-oder-informieren
quelle: 04_05_mistakes.pdf, Folie 24

Bei der Anfrage schlägt das System eine Aktion zur Bestätigung vor. Bei der Informationsanreicherung bestimmt der Mensch die Aktion anhand der zusätzlich angezeigten Informationen selbst.

## Frage: Woran erkennt man, dass eine Aktion rückgängig gemacht wurde?
id: undo-oder-reparatur
quelle: 04_05_mistakes.pdf, Folie 30

Der frühere Zustand wird wiederhergestellt. Eine Reparatur kann stattdessen nur die Auswirkung behandeln.

## Frage: Wie wirkt eine Leitplanke bei einer falschen Vorhersage?
id: leitplanke
quelle: 04_05_mistakes.pdf, Folien 32, 38

Sie begrenzt die zulässige Ausgabe oder Aktion durch dieselbe Regel, die auch für alle anderen Vorhersagen gilt.

## Frage: Welche zwei Bestandteile braucht ein Mechanismus für Fehlererkennung und Wiederherstellung?
id: erkennung-und-reaktion
quelle: 04_05_mistakes.pdf, Folien 40, 46

Einen Mechanismus zur Erkennung und eine festgelegte Reaktion, etwa den Wechsel in einen eingeschränkten Betriebsmodus.

## Frage: Welches Ziel hat die Isolation weniger kritischer von kritischen Komponenten?
id: containment
quelle: 04_05_mistakes.pdf, Folien 53, 61

Sie soll die Ausbreitung von Fehlern auf kritische Komponenten verhindern.

## Aufgabe: Fehlvorhersagen im Fotoarchiv
id: fotoarchiv-fehlerfolgen
quelle: Uebung_E2_Aufgaben_ueberarbeitet.pdf, Aufgabe E2 A2

Ein Fotoarchiv markiert vermeintliche Duplikate und soll sie automatisch aussortieren. Entwirf je eine Maßnahme mit menschlicher Beteiligung vor der Aktion, mit Rückgängig-Funktion und mit einer Leitplanke. Gib jeweils an, welche Folge einer Fehlvorhersage abgefangen wird und welcher Aufwand entsteht.
