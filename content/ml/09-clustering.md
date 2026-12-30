---
id: clustering
title: Clustering als unüberwachte Lernaufgabe
icon: 🧩
---

## Karte: Struktur in Daten finden
quelle: ML09-Clustering_OER_final.pdf, Folien 2-4

Clustering gruppiert Instanzen ohne vorgegebene Klassenlabels. Eine Gruppierung fasst ähnliche Instanzen zusammen und beschreibt den Datensatz durch seine Cluster. Welche Gruppen entstehen, hängt von Repräsentation und Lernverfahren ab.

## Karte: Arten von Clustering
quelle: ML09-Clustering_OER_final.pdf, Folien 5-6

Partitionierende Verfahren teilen Daten in Gruppen. Hierarchische Verfahren lernen eine verschachtelte Struktur. Prototypbasierte Verfahren beschreiben Gruppen durch repräsentative Vektoren. Dichtebasierte Verfahren nutzen die Anhäufung von Datenpunkten.

<table>
  <thead>
    <tr><th scope="col">Verfahren</th><th scope="col">Ergebnis oder Kriterium</th></tr>
  </thead>
  <tbody>
    <tr><td>Partitionierend</td><td>Eindeutige Aufteilung der Punkte</td></tr>
    <tr><td>Hierarchisch</td><td>Verschachtelte Gruppen</td></tr>
    <tr><td>Prototypbasiert</td><td>Repräsentant je Gruppe</td></tr>
    <tr><td>Dichtebasiert</td><td>Gruppen in Bereichen hoher Punktdichte</td></tr>
  </tbody>
</table>

## Karte: Clusterstruktur als Lernergebnis
quelle: ML09-Clustering_OER_final.pdf, Folien 4, 6-7

Das Lernverfahren liefert die Gruppierung selbst. In der Vorlesung wird diese Aufgabe als Beschreibung vorhandener Daten behandelt. Der Aufbau der Clusterstruktur ist das Ergebnis der Lernphase.

## Frage: Wodurch unterscheidet sich Clustering vom überwachten Klassifizieren?
id: clustering-klassifikation
quelle: ML09-Clustering_OER_final.pdf, Folien 2-4

Es gibt keine vorgegebenen Zielklassen als Trainingslabels. Die Struktur wird aus den Daten gelernt.

## Frage: Was unterscheiden partitionierendes und hierarchisches Clustering?
id: clustering-arten
quelle: ML09-Clustering_OER_final.pdf, Folie 5

Das erste erzeugt eine Aufteilung der Punkte, das zweite eine verschachtelte Gruppenstruktur.

## Aufgabe: Clusterstruktur auswählen
id: cluster-strukturen
quelle: ML09-Clustering_OER_final.pdf, Folien 2-6

Ein Team möchte ähnliche Messungen zusammenfassen. Einmal soll genau eine Gruppe pro Messung angegeben werden, einmal eine verschachtelte Übersicht über Gruppen. Ordne beide Ziele einer Verfahrensart zu und begründe, welche Rolle Klassenlabels spielen.
