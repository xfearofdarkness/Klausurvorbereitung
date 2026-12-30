---
id: kovarianz-korrelation
title: Kovarianz und Pearson-Korrelation
icon: 📈
---

## Karte: Gemeinsame Abweichungen messen
quelle: Stochastik - Kapitel 13 - Kovarianz und Korrelation.pdf, Folien 262-263

Die Kovarianz mittelt das Produkt der Abweichungen vom jeweiligen Erwartungswert. \[\mathrm{Cov}(X,Y)=\mathbb E((X-\mathbb E(X))(Y-\mathbb E(Y)))\] In \(\mathbb V(X+Y)\) kommt zusätzlich zu den Einzelvarianzen der Term \(2\mathrm{Cov}(X,Y)\) vor.

## Karte: Vorzeichen und Unabhängigkeit
quelle: Stochastik - Kapitel 13 - Kovarianz und Korrelation.pdf, Folien 264-268

Positive Kovarianz zeigt tendenziell gleichgerichtete Abweichungen, negative zeigt gegengerichtete. Unabhängigkeit impliziert Kovarianz null. Auch eine abhängige Beziehung kann Kovarianz null ergeben, im Folienbeispiel bei einer symmetrischen \(X\)-Verteilung und \(Y=X^2\).

<table>
  <caption>Lineare und quadratische Beziehung bei gleich wahrscheinlichen X-Werten</caption>
  <thead>
    <tr><th scope="col">X</th><th scope="col">−2</th><th scope="col">−1</th><th scope="col">0</th><th scope="col">1</th><th scope="col">2</th><th scope="col">Cov</th></tr>
  </thead>
  <tbody>
    <tr><td>Y = X</td><td>−2</td><td>−1</td><td>0</td><td>1</td><td>2</td><td>2</td></tr>
    <tr><td>Y = X²</td><td>4</td><td>1</td><td>0</td><td>1</td><td>4</td><td>0</td></tr>
  </tbody>
</table>

## Karte: Rechenform der Kovarianz
quelle: Stochastik - Kapitel 13 - Kovarianz und Korrelation.pdf, Folien 266, 272

\(\mathrm{Cov}(X,Y)=\mathbb E(XY)-\mathbb E(X)\mathbb E(Y)\). Die Kovarianz ist symmetrisch, verschiebungsinvariant und linear in jedem Argument. \(\mathrm{Cov}(X,X)=\mathbb V(X)\).

## Karte: Pearson-Koeffizient
quelle: Stochastik - Kapitel 13 - Kovarianz und Korrelation.pdf, Folien 273-275, 279

Für positive Standardabweichungen normiert \(\rho_{XY}=\frac{\mathrm{Cov}(X,Y)}{\sigma_X\cdot\sigma_Y}\) die Kovarianz auf den Bereich von −1 bis +1. Die Endpunkte entsprechen einem perfekten linearen Zusammenhang mit negativem bzw. positivem Vorzeichen. Eine Korrelation ist kein Kausalnachweis.

## Frage: Reicht Kovarianz null für Unabhängigkeit?
id: nullkovarianz
quelle: Stochastik - Kapitel 13 - Kovarianz und Korrelation.pdf, Folien 266-268

Nein. Der Zusammenhang kann nichtlinear sein. Die Folien zeigen \(Y=X^2\) mit Kovarianz null.

## Frage: Wodurch teilt der Pearson-Koeffizient die Kovarianz?
id: pearson-normierung
quelle: Stochastik - Kapitel 13 - Kovarianz und Korrelation.pdf, Folie 274

Durch das Produkt der beiden Standardabweichungen.

## Aufgabe: Linear und quadratisch vergleichen
id: kovarianz-vergleichen
quelle: Stochastik - Kapitel 13 - Kovarianz und Korrelation.pdf, Folien 267-268, 272

\(X\) nimmt −3, 0 und 3 gleich wahrscheinlich an. Berechne die Kovarianz einmal für \(Y=X\) und einmal für \(Y=X^2\). Vergleiche beide Ergebnisse.
