---
id: lernaufgaben
title: Lernaufgaben und Klassifikation
icon: 🧠
---

## Karte: Aufgabe, Qualitätsmaß und Erfahrung
tag: def
quelle: ML01-Einfuehrung_OER_final.pdf, Folien 31-34

Lernen bedeutet, sich mit Erfahrung \(E\) bei einer Aufgabe \(T\) in Bezug auf ein Qualitätsmaß \(P\) zu verbessern. Beim Dame-Beispiel sind Spiele gegen sich selbst die Erfahrung und der Anteil gewonnener Spiele in der Weltmeisterschaft das Qualitätsmaß.

## Karte: Von Trainingsdaten zum Modell
quelle: ML01-Einfuehrung_OER_final.pdf, Folien 38-41

Die Erfahrung liegt meist als Trainingsdatensatz vor. Jedes Element daraus ist eine Instanz. Beim Lernen wird eine zur Aufgabe passende Ausprägung eines Modelltyps anhand der Daten gesucht. Das Qualitätsmaß dient dazu, die gelernte Hypothese zu prüfen, bevor das Modell angewendet wird.

## Karte: Lernarten und Induktion
quelle: ML01-Einfuehrung_OER_final.pdf, Folien 39, 42

Die Folien ordnen Klassifikation dem überwachten und Clustering dem unüberwachten Lernen zu. Als dritte Lernart nennen sie Verstärkungslernen. Induktives Lernen nutzt beobachtete Trainingsbeispiele, um eine Hypothese für unbeobachtete Beispiele aufzustellen.

## Karte: Klassifikation und Regression
quelle: ML02-Klassifikation_OER_final.pdf, Folien 4-6

Klassifikation verwendet ein diskretes Zielattribut mit vordefinierten Klassen. Bei der Regression ist das Zielattribut kontinuierlich. Der Klassifikator lernt aus beschreibenden Attributen und bekannten Zielwerten eine Abbildung für die spätere Vorhersage.

## Karte: Nominal, ordinal und metrisch
quelle: ML02-Klassifikation_OER_final.pdf, Folie 7

Nominale Merkmale lassen sich auf Gleichheit prüfen. Ordinale Merkmale besitzen zusätzlich eine natürliche Ordnung, etwa klein, mittel, groß. Bei metrischen Merkmalen sind numerische Differenzen aussagekräftig.

## Karte: Lernphase und Vorhersagephase
quelle: ML02-Klassifikation_OER_final.pdf, Folie 8

In der Lernphase setzt ein zum Modell passender Algorithmus beschriftete Trainingsdaten in einen trainierten Klassifikator um. Bei der Vorhersage ordnet dieser einer neuen Instanz anhand ihrer beschreibenden Merkmale eine Klasse zu.

## Frage: Wofür stehen \(T\), \(P\) und \(E\) in der formalen Lernaufgabe?
id: tpe
quelle: ML01-Einfuehrung_OER_final.pdf, Folie 32

\(T\) steht für die Aufgabe, \(P\) für das Qualitätsmaß und \(E\) für die Erfahrung, mit der sich die Leistung verbessern soll.

## Frage: Was ist eine Instanz in den Trainingsdaten?
id: instanz
quelle: ML01-Einfuehrung_OER_final.pdf, Folien 40-41

Ein einzelnes Element des Datensatzes.

## Frage: Was ist die Grundidee des induktiven Lernens?
id: induktion
quelle: ML01-Einfuehrung_OER_final.pdf, Folie 42

Aus beobachteten Trainingsbeispielen wird auf die allgemeine, auch für unbeobachtete Beispiele gültige Zielfunktion geschlossen.

## Frage: Wie unterscheidet sich das Zielattribut bei Klassifikation und Regression?
id: zielattribut
quelle: ML02-Klassifikation_OER_final.pdf, Folie 4

Bei Klassifikation ist es diskret, bei Regression kontinuierlich.

## Frage: Welche Vergleiche erlauben nominale, ordinale und metrische Attribute?
id: attributskalen
quelle: ML02-Klassifikation_OER_final.pdf, Folie 7

Nominale erlauben Gleichheitsvergleiche. Ordinale lassen sich zusätzlich ordnen. Bei metrischen Attributen sind auch Differenzen aussagekräftig.

## Aufgabe: Lernaufgaben beschreiben
id: lernaufgaben-beschreiben
quelle: uebung_01.pdf, Aufgabe 2

Ein System soll die Beliebtheit neuer Lernvideos vorhersagen. Beschreibe eine mögliche Lernaufgabe mit Aufgabe \(T\), Qualitätsmaß \(P\) und Erfahrung \(E\). Formuliere je eine Variante mit einer diskreten Klasse und einer kontinuierlichen Zielgröße.
