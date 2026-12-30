---
id: grundraeume
title: Grundräume und Ereignisse
icon: 🎯
---

## Karte: Grundraum und Ereignis
tag: def
quelle: Stochastik - Kapitel 2 - Grundräume und Ereignisse.pdf, Folien 23-25

Der elementare Grundraum \(\Omega\) ist die abzählbare Menge der möglichen Ergebnisse \(\omega\). Ein Ereignis ist eine Teilmenge \(A\subseteq\Omega\) und tritt ein, wenn \(\omega\in A\) gilt. \(\Omega\) ist das sichere Ereignis, \(\emptyset\) das unmögliche.

## Karte: Ereignisse verknüpfen
quelle: Stochastik - Kapitel 2 - Grundräume und Ereignisse.pdf, Folien 28-30

In \(A\cap B\) treten beide Ereignisse ein, in \(A\cup B\) mindestens eines. Das Komplement \(A^c\) enthält alle Ergebnisse außerhalb von \(A\). \(A\setminus B=A\cap B^c\) beschreibt „\(A\) tritt ein, \(B\) bleibt aus“.

## Karte: Disjunktheit und de Morgan
quelle: Stochastik - Kapitel 2 - Grundräume und Ereignisse.pdf, Folien 30-33

Zwei Ereignisse sind disjunkt, wenn \(A\cap B=\emptyset\). Paarweise disjunkt bedeutet, dass dies für jedes Paar verschiedener Ereignisse gilt. Die de Morganschen Regeln lauten \((A\cup B)^c=A^c\cap B^c\) und \((A\cap B)^c=A^c\cup B^c\).

## Karte: Zufallsvariable und Urbild
quelle: Stochastik - Kapitel 2 - Grundräume und Ereignisse.pdf, Folien 34-37

Eine reelle Zufallsvariable ist eine Abbildung \(X:\Omega\to\mathbb R\). Für einen Ausgang \(\omega\) ist \(X(\omega)\) ihre Realisierung. Das Urbild einer Menge \(M\subseteq\mathbb R\) umfasst die Ausgänge mit \(X(\omega)\in M\). Ist \(X\) beim zweifachen Würfelwurf die Augensumme, dann gehört etwa \((1,4)\) zum Ereignis \(\{X=5\}\).

## Karte: Versuche und Häufigkeiten
quelle: Stochastik - Kapitel 2 - Grundräume und Ereignisse.pdf, Folien 41-43

Ein ideales Zufallsexperiment hat einen zufälligen Ausgang und ist unter gleichen, sich gegenseitig nicht beeinflussenden Bedingungen wiederholbar. Die absolute Häufigkeit \(h_{n,a}(A)\) zählt die Versuche mit \(A\), die relative Häufigkeit ist \(r_{n,a}(A)=\frac{h_{n,a}(A)}{n}\).

## Frage: Wie hängen Grundraum, Ergebnis und Ereignis zusammen?
id: grundraum-ereignis
quelle: Stochastik - Kapitel 2 - Grundräume und Ereignisse.pdf, Folien 23-25

\(\Omega\) enthält alle Ergebnisse \(\omega\). Ein Ereignis \(A\) ist eine Teilmenge von \(\Omega\) und tritt ein, wenn das Ergebnis in \(A\) liegt.

## Frage: Welches Ereignis beschreibt \(A\setminus B\)?
id: mengendifferenz
quelle: Stochastik - Kapitel 2 - Grundräume und Ereignisse.pdf, Folien 28-29

\(A\) tritt ein und \(B\) bleibt aus. Es gilt \(A\setminus B=A\cap B^c\).

## Frage: Wann sind mehrere Ereignisse paarweise disjunkt?
id: paarweise-disjunkt
quelle: Stochastik - Kapitel 2 - Grundräume und Ereignisse.pdf, Folien 30-31

Der Durchschnitt jedes Paars mit unterschiedlichen Indizes ist leer.

## Frage: Welche Ausgänge umfasst das Urbild von \(M\) unter \(X\)?
id: urbild
quelle: Stochastik - Kapitel 2 - Grundräume und Ereignisse.pdf, Folien 34-36

Alle \(\omega\in\Omega\), für die \(X(\omega)\in M\) gilt.

## Frage: Wie erhält man aus der absoluten die relative Häufigkeit?
id: relative-haeufigkeit
quelle: Stochastik - Kapitel 2 - Grundräume und Ereignisse.pdf, Folie 42

Man dividiert die absolute Häufigkeit des Ereignisses durch die Gesamtzahl der Versuche.

## Aufgabe: Grundraum einer Ziehung
id: ungeordnete-ziehung
quelle: Stochastik - Übungsserie 01 - Aufgaben.pdf, Aufgabe 1.1

In einer Box liegen fünf unterscheidbare Plättchen, nummeriert von 1 bis 5. Drei werden gleichzeitig gezogen. Gib einen geeigneten Grundraum an und erkläre, wofür ein Element dieses Grundraums steht.

## Aufgabe: Gewinn als Zufallsvariable
id: gewinnvariable
quelle: Stochastik - Übungsserie 01 - Aufgaben.pdf, Aufgabe 1.11

Ein Würfel wird höchstens viermal geworfen. Das Spiel endet bei der ersten Fünf. Je nach Wurf erhältst du dann 18, 12, 6 oder 3 Euro. Wenn keine Fünf fällt, verlierst du 4 Euro. Gib einen Grundraum an und definiere die Gewinnvariable darauf.
