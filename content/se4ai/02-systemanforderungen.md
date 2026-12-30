---
id: systemanforderungen
title: Systemanforderungen und Annahmen
icon: 📋
---

## Karte: Zielzustand und Schnittstelle
quelle: 03_requirements.pdf, Folien 38-39, 46

Eine Systemanforderung beschreibt die gewünschte Wirkung in der Umgebung. Die Softwarespezifikation beschreibt das Verhalten an beobachtbaren Schnittstellen zwischen Software und Umgebung, etwa an Eingaben und Ausgaben.

## Karte: REQ, ASM und SPEC
quelle: 03_requirements.pdf, Folien 46-47, 52

Annahmen über die Umgebung verbinden die Systemanforderung mit der Softwarespezifikation. In der Notation der Vorlesung folgt REQ aus ASM und SPEC zusammen. Fehler können aus einer ungeeigneten Anforderung, einer fehlenden oder falschen Annahme oder einer verletzten Spezifikation entstehen.

## Karte: Anforderungen herleiten
quelle: 03_requirements.pdf, Folie 57

Zuerst werden Umgebung und Softwarekomponenten bestimmt und die gewünschte Wirkung formuliert. Danach werden Schnittstellen und Annahmen festgehalten. Für die Spezifikation wird geprüft, ob sie unter diesen Annahmen zur gewünschten Wirkung führt.

## Karte: Stakeholder und Erhebung
quelle: 03_requirements.pdf, Folien 68, 70, 73

Stakeholder sind Personen und Stellen mit Interesse am Vorhaben oder möglichen Auswirkungen darauf. Dazu zählen auch Betroffene, Betrieb, Entwicklung und Aufsicht. Interviews, Beobachtung, Workshops und Dokumentenstudium können unterschiedliche Bedürfnisse sichtbar machen.

## Karte: Konflikte und Validierung
quelle: 03_requirements.pdf, Folien 75, 78, 80

Anforderungskonflikte werden durch Prioritäten, Entscheidungen, Kompromisse oder Konfigurationen bearbeitet. Die Gründe für Entscheidungen werden dokumentiert. Bei Reviews und mit Prototypen prüfen Stakeholder Lücken und Verständlichkeit. Umweltannahmen werden auf Realismus und Vollständigkeit geprüft.

## Frage: Worauf beziehen sich REQ und SPEC?
id: requirement-specification
quelle: 03_requirements.pdf, Folien 39, 46

REQ beschreibt die gewünschte Wirkung in der Umgebung. SPEC beschreibt, was die Software an der Schnittstelle zur Umgebung umsetzen soll.

## Frage: Welche Rolle spielen Umweltannahmen für eine Systemanforderung?
id: annahmen
quelle: 03_requirements.pdf, Folien 46-47

Sie schließen die Lücke zwischen der Implementierung an der Schnittstelle und der gewünschten Wirkung in der Umgebung.

## Frage: Welche drei Arten von Ursachen können die Erfüllung einer Anforderung verhindern?
id: req-asm-spec-fehler
quelle: 03_requirements.pdf, Folie 52

Die Anforderung kann ungeeignet sein, eine Umweltannahme kann fehlen oder falsch sein, oder die Softwarespezifikation kann falsch sein oder verletzt werden.

## Frage: Welche Personen und Stellen zählen zu den Stakeholdern?
id: stakeholder
quelle: 03_requirements.pdf, Folie 68

Alle mit einem Interesse am System oder möglichen Auswirkungen durch das System, einschließlich Nutzenden, Betrieb, Entwicklung und anderer Betroffener.

## Aufgabe: Wirkung, Spezifikation und Annahmen
id: anforderung-modellieren
quelle: 03_requirements.pdf, Folien 38-39, 47, 57

Ein Bibliothekssystem prognostiziert, welche Rückgaben voraussichtlich zu spät eintreffen, und verschickt Erinnerungen. Formuliere eine gewünschte Wirkung in der Bibliothek, eine Spezifikation für das Softwareverhalten und zwei zugehörige Umweltannahmen. Prüfe, wie sich das Scheitern einer Annahme auf die gewünschte Wirkung auswirkt.
