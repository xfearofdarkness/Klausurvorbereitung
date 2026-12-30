---
id: bedingte-wahrscheinlichkeit
title: Bedingte Wahrscheinlichkeit und Bayes
icon: 🔀
---

## Karte: Bedingte Wahrscheinlichkeit
tag: formel
quelle: Stochastik - Kapitel 8 - Bedingte Wahrscheinlichkeiten.pdf, Folie 171

Für \(\mathbb P(B)>0\) gilt \(\mathbb P(A\mid B)=\frac{\mathbb P(A\cap B)}{\mathbb P(B)}\). Daraus ergibt sich \(\mathbb P(B)\cdot\mathbb P(A\mid B)=\mathbb P(A\cap B)\).

## Karte: Multiplikationsregel
quelle: Stochastik - Kapitel 8 - Bedingte Wahrscheinlichkeiten.pdf, Folie 173

Die Wahrscheinlichkeit eines Pfades ist das Produkt aus der Wahrscheinlichkeit des ersten Ereignisses und den bedingten Wahrscheinlichkeiten der weiteren Ereignisse. Jede Bedingung umfasst alle vorangegangenen Ereignisse des Pfades. Die Regel setzt voraus, dass die verwendeten bedingten Wahrscheinlichkeiten definiert sind.

## Karte: Totale Wahrscheinlichkeit
tag: formel
quelle: Stochastik - Kapitel 8 - Bedingte Wahrscheinlichkeiten.pdf, Folie 174

Die paarweise disjunkten Ereignisse \(A_j\) bilden zusammen \(\Omega\). Dann gilt \[\mathbb P(B)=\sum_{j=1}^{\infty}\mathbb P(A_j)\cdot\mathbb P(B\mid A_j).\] Ein Zweig mit \(\mathbb P(A_j)=0\) trägt den Summanden 0 bei.

## Karte: Satz von Bayes
quelle: Stochastik - Kapitel 8 - Bedingte Wahrscheinlichkeiten.pdf, Folie 176

Für dieselbe Zerlegung und \(\mathbb P(B)>0\) gilt \[\mathbb P(A_k\mid B)=\frac{\mathbb P(A_k)\cdot\mathbb P(B\mid A_k)}{\mathbb P(B)}.\] Die Wahrscheinlichkeit von \(A_k\) vor der Beobachtung heißt a priori, die bedingte Wahrscheinlichkeit nach Beobachtung von \(B\) a posteriori.

## Karte: Beispiel mit Wettervorhersage
tag: beispiel
quelle: Stochastik - Kapitel 8 - Bedingte Wahrscheinlichkeiten.pdf, Folien 180-182

Die Vorhersage lautet mit Wahrscheinlichkeit \(0{,}6\) „schön“ und sonst „schlecht“. Die jeweilige Trefferquote beträgt \(0{,}8\) bzw. \(0{,}9\). Schönes Wetter hat damit Wahrscheinlichkeit \(0{,}8\cdot0{,}6+(1-0{,}9)\cdot0{,}4=0{,}52\). Bei schönem Wetter war die gute Vorhersage mit Wahrscheinlichkeit \(\frac{0{,}8\cdot0{,}6}{0{,}52}\approx0{,}92\) richtig.

## Frage: Wie ist \(\mathbb P(A\mid B)\) definiert?
id: bedingte-definition
quelle: Stochastik - Kapitel 8 - Bedingte Wahrscheinlichkeiten.pdf, Folie 171

Für \(\mathbb P(B)>0\) ist es der Quotient \(\frac{\mathbb P(A\cap B)}{\mathbb P(B)}\).

## Frage: Welche Faktoren werden für die Wahrscheinlichkeit eines Pfades multipliziert?
id: pfadprodukt
quelle: Stochastik - Kapitel 8 - Bedingte Wahrscheinlichkeiten.pdf, Folie 173

Die Wahrscheinlichkeit des ersten Ereignisses und für jedes weitere dessen Wahrscheinlichkeit bedingt auf alle vorherigen Ereignisse des Pfades.

## Frage: Wie berechnet man \(\mathbb P(B)\) aus einer disjunkten Zerlegung des Grundraums?
id: totale-wahrscheinlichkeit
quelle: Stochastik - Kapitel 8 - Bedingte Wahrscheinlichkeiten.pdf, Folie 174

Durch Summieren von \(\mathbb P(A_j)\cdot\mathbb P(B\mid A_j)\) über alle Teile. Ein Teil mit Wahrscheinlichkeit 0 trägt 0 bei.

## Frage: Wie erhält man \(\mathbb P(A_k\mid B)\) mit dem Satz von Bayes?
id: bayes
quelle: Stochastik - Kapitel 8 - Bedingte Wahrscheinlichkeiten.pdf, Folie 176

Man dividiert \(\mathbb P(A_k)\cdot\mathbb P(B\mid A_k)\) durch \(\mathbb P(B)>0\).

## Aufgabe: Produktion und Bruchware
id: bruchware-zuordnen
quelle: Stochastik - Übungsserie 05 - Aufgaben.pdf, Aufgabe 5.4

Drei Bäckereien liefern 20 %, 30 % und 50 % aller Packungen. Von den Packungen der einzelnen Bäckereien enthalten 5 %, 8 % bzw. 12 % Bruchware. Wie wahrscheinlich ist Bruchware in einer zufällig gewählten Packung? Wie wahrscheinlich stammt eine Packung mit Bruchware von der dritten Bäckerei?
