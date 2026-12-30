---
id: datenbanksysteme
title: Aufbau relationaler Datenbanksysteme
icon: 🗄️
---

## Karte: Daten, Schema und Datenbankmanagementsystem
quelle: Datenbanksysteme__2026_10_13__Vorlesung_01__Einfuehrung.pdf, Folien 8-14

Das DBMS bearbeitet Anfragen und Änderungen, regelt parallele Zugriffe und schützt die Konsistenz. Zum System gehört die Beschreibung der Datenstruktur. Die gespeicherten Werte sind die konkreten Daten, auf denen diese Struktur angewendet wird.

## Karte: Tabellen, Zugriff und Katalog
quelle: Datenbanksysteme__2026_10_13__Vorlesung_01__Einfuehrung.pdf, Folien 9-10

Nach Codds Regeln werden Informationen als Tabellenwerte beschrieben. Eine Zelle lässt sich über Tabellenname, Spaltenname und Primärschlüssel der Zeile erreichen. Auch der Katalog ist als relationale Information abfragbar. Fehlende Informationen werden systematisch durch NULL repräsentiert.

## Karte: Sprache und Datenunabhängigkeit
quelle: Datenbanksysteme__2026_10_13__Vorlesung_01__Einfuehrung.pdf, Folien 10-12

Eine relationale Datensprache deckt Definition, Manipulation, Integritätsregeln, Rechte und Transaktionsgrenzen ab. Physische Änderungen an Speicherung oder Zugriffspfaden sollen die Anwendungen nicht beeinträchtigen. Die Folien unterscheiden davon Änderungen an der logischen Struktur und an der Verteilung der Daten.

## Karte: ANSI/SPARC in drei Ebenen
quelle: Datenbanksysteme__2026_10_13__Vorlesung_01__Einfuehrung.pdf, Folie 15

Die externe Ebene enthält Anwendungssichten. Die konzeptionelle Ebene beschreibt Struktur und Zugriff auf die Daten. Die interne Ebene organisiert physische Speicherung, konkurrierende Zugriffe und Konsistenzmechanismen.

<table>
  <thead>
    <tr><th scope="col">Sicht</th><th scope="col">Beispiel für ihre Aufgabe</th></tr>
  </thead>
  <tbody>
    <tr><td>Extern</td><td>Anwendung zeigt den benötigten Ausschnitt</td></tr>
    <tr><td>Konzeptionell</td><td>Datenstruktur und Zugriff beschreiben</td></tr>
    <tr><td>Intern</td><td>Speicherorganisation und Zugriffspfade festlegen</td></tr>
  </tbody>
</table>

## Karte: Deklarative Abfragen
quelle: Datenbanksysteme__2026_10_13__Vorlesung_01__Einfuehrung.pdf, Folien 16-18, 23

SQL gehört zu den deklarativen Sprachen. Die Relationenalgebra arbeitet mit Relationen als Eingaben und Ergebnissen. Damit sind Operationen wie Selektion, Projektion und Produkt kombinierbar.

## Frage: Welche Aufgaben übernimmt ein DBMS?
id: dbms-aufgaben
quelle: Datenbanksysteme__2026_10_13__Vorlesung_01__Einfuehrung.pdf, Folien 13-14

Es bearbeitet Anfragen und Änderungen, regelt Zugriffe und stellt Datenkonsistenz sicher.

## Frage: Wie wird nach Codds Zugriffsregel ein Datenwert angesprochen?
id: adressierung
quelle: Datenbanksysteme__2026_10_13__Vorlesung_01__Einfuehrung.pdf, Folie 9

Über Tabellennamen, Spaltennamen und Primärschlüssel der Zeile.

## Frage: Welche drei Ebenen unterscheidet ANSI/SPARC?
id: ansi-sichten
quelle: Datenbanksysteme__2026_10_13__Vorlesung_01__Einfuehrung.pdf, Folie 15

Externe Anwendungssichten, konzeptionelles Schema und interne Speicherorganisation.

## Aufgabe: Änderungen den Schemaebenen zuordnen
id: schemaebenen-zuordnen
quelle: Datenbanksysteme__2026_10_13__Vorlesung_01__Einfuehrung.pdf, Folien 11, 15

Eine Kursanwendung zeigt Teilnehmenden nur ihre Anmeldungen. Die Administration definiert Tabellen und Zugriffsrechte. Die Speicherung erhält einen zusätzlichen Index. Ordne jede Entscheidung einer Schemaebene zu und nenne ein Ziel der physischen Datenunabhängigkeit.
