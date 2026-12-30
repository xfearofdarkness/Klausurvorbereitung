---
id: entscheidungsbaeume
title: Entscheidungsbäume und ID3
icon: 🌳
---

## Karte: Mit einem Baum klassifizieren
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folien 4-5

Ein innerer Knoten testet ein Attribut. Der Zweig zum passenden Attributwert führt zum nächsten Knoten. Am Blatt steht die Klasse. Die Klassifikation beginnt an der Wurzel.

## Karte: Top-down-Induktion mit ID3
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folien 10, 20, 26

Der Wurzel werden zunächst alle Trainingsbeispiele zugewiesen. Sind sie an einem Knoten alle derselben Klasse zugeordnet, wird dieser zum Blatt. Sonst wählt ID3 das Attribut mit dem höchsten Informationsgewinn und verteilt die Beispiele auf die passenden Kindknoten. Die gierige Auswahl garantiert kein globales Optimum.

## Karte: Binäre Entropie
tag: formel
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folien 16-17

Für die Anteile \(p_+\) und \(p_-\) gilt \(\mathrm{Ent}(S)=-p_+\log_2 p_+-p_-\log_2 p_-\) mit \(0\cdot\log_2 0=0\). Die Entropie ist 0 bei einer reinen Klasse und 1 bei gleich vielen positiven und negativen Beispielen.

## Karte: Informationsgewinn
tag: formel
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folie 20

\[\mathrm{Gain}(S,A)=\mathrm{Entropy}(S)-\sum_{v\in\mathrm{Values}(A)}\frac{\lvert S_v\rvert}{\lvert S\rvert}\mathrm{Entropy}(S_v)\]

\(S_v\) enthält die Beispiele mit Attributwert \(v\). Das Gewicht jeder Teilmenge ist ihr Anteil an der Stichprobe \(S\).

## Karte: Überanpassung und Pruning
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folien 44-45, 47

Bei Überanpassung hat eine Hypothese einen geringeren Trainingsfehler, aber einen höheren wahren Fehler als eine Alternative. Beim Reduced Error Pruning wird ein Teilbaum durch ein Blatt ersetzt, wenn dies die Qualität auf separaten Validierungsdaten am besten erhält oder verbessert. Die Schritte enden, sobald weiteres Beschneiden die Qualität mindert.

## Karte: Kontinuierliche und vielwertige Attribute
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folien 56-57, 59

Für kontinuierliche Attribute kommen Schwellen zwischen benachbarten sortierten Werten mit unterschiedlichen Klassen infrage. Der Informationsgewinn kann Merkmale mit vielen Ausprägungen bevorzugen. Gain Ratio ist ein alternatives Auswahlmaß.

## Frage: Wie liefert ein Entscheidungsbaum die Vorhersage für eine neue Instanz?
id: baum-vorhersage
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folien 4-5

Von der Wurzel aus folgt man bei jedem Attributtest dem passenden Zweig. Das erreichte Blatt liefert die Klasse.

## Frage: Wann beträgt die binäre Entropie 0 bzw. 1?
id: entropie-extreme
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folie 16

Sie ist 0, wenn alle Beispiele dieselbe Klasse haben, und 1, wenn beide Klassen gleich häufig sind.

## Frage: Wie wählt ID3 sein Entscheidungsattribut für einen Knoten?
id: id3-attributwahl
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folie 20

Es nimmt das Attribut mit der größten Abnahme der Entropie nach Gewichtung der entstehenden Teilmengen.

## Frage: Woran misst Reduced Error Pruning den Effekt einer Beschneidung?
id: reduced-error-pruning
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folie 47

An der Klassifikationsgüte auf einer separaten Validierungsmenge.

## Frage: Wie bestimmt man Kandidaten für Schwellen eines kontinuierlichen Attributs?
id: schwellenwerte
quelle: ML03-Entscheidungsbäume_OER_final.pdf, Folie 57

Man sortiert die Werte und prüft Schwellen zwischen benachbarten Werten mit unterschiedlichen Klassen.

## Aufgabe: Wurzel eines Entscheidungsbaums
id: id3-trennmerkmal
quelle: uebung_02.pdf, Aufgabe 4

Vier Beispiele haben die Merkmale Form und Farbe sowie die Zielklasse. Rund, rot und rund, blau sind beide positiv. Eckig, rot und eckig, blau sind beide negativ. Berechne für Form und Farbe den Informationsgewinn. Welches Merkmal wählt ID3 für die Wurzel?
