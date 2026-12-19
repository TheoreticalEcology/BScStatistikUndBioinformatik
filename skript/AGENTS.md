# AGENTS.md – Skript „Grundlagen der Statistik“

Dieser Ordner enthält den Quelltext des Skripts „Grundlagen der Statistik. Eine Einführung in die angewandte Statistik“ (knitr/LaTeX, `GrundlagenDerStatistik.Rnw`). Allgemeine Ziele und Aufbau der Vorlesung stehen in der `AGENTS.md` im Hauptordner.

## Ziel des Skripts

Das Skript ist ein kurzes Lehrbuch, das die Vorlesung ideal begleitet. Es ist keine Zusammenfassung der Vorlesung und folgt nicht Woche für Woche den Vorlesungsterminen, sondern ordnet den Stoff so, wie er sich am besten verstehen lässt. Die Vorlesung darf erwähnt werden, das Skript muss aber für sich allein lesbar sein.

## Leitlinien

- **Einführung für Biologen:** Zielgruppe sind Studierende der Biologie ohne Vorkenntnisse in Statistik. Beispiele kommen möglichst aus Biologie und Ökologie und sind so gewählt, dass sie ohne Fachwissen aus anderen Gebieten verständlich sind.
- **Verständnis vor Technik:** Im Mittelpunkt stehen die Ideen hinter den Methoden: Was ist der datengenerierende Prozess, was sagt ein p-Wert, warum braucht man Modellselektion, wann sind kausale Schlüsse möglich? Rezepte und Bedienungsanleitungen sind zweitrangig.
- **Geringe Mathematikanforderungen:** Formeln nur dort, wo sie das Verständnis unterstützen, und immer in Worten erklärt. Keine Herleitungen um ihrer selbst willen. Anschauliche Abbildungen sind oft besser als Formeln.
- **Klarheit:** Kurze, klare Sätze, sauber definierte Begriffe, eine einheitliche Notation. Jedes Kapitel hat einen erkennbaren roten Faden und schließt an das vorherige an.
- **Vollständigkeit:** Alle Konzepte, die in der Vorlesung behandelt und in der Klausur erwartet werden, sind im Skript erklärt. Es soll keine Lücken geben, die man nur mit den Folien schließen kann.
- **Breite statt Detail:** Der Ton ist erklärend und eher breit; nicht jedes Detail und jeder Spezialfall muss vorkommen. Für Vertiefungen wird auf Literatur verwiesen.
- **R nur, wo es dem Verständnis dient:** Die praktische Arbeit mit R (Bedienung, Daten einlesen, Code der Vorlesung) gehört auf die Website. Im Skript erscheint R-Code nur, wenn er ein Konzept anschaulich macht.
- **Fachlich korrekt und belegt:** Aussagen sind korrekt, auch wenn sie vereinfacht sind. Zahlen, Beispiele und Zitate sind belegt; Literatur steht in `Literatur.bib`.

## Aufbau

1. Einleitung
2. Daten und deskriptive Statistik
3. Datengenerierender Prozess und statistische Modelle
4. Hypothesentests
5. Maximum Likelihood und Konfidenzintervalle
6. Bayes'sche Statistik
7. Lineare Regression
8. Multiple Regression
9. Kausalität und Modellselektion
10. Generalisierte lineare Modelle
11. Maschinelles Lernen
12. Versuchsplanung
13. Schlussbetrachtung: statistisch denken

Die Reihenfolge ist bewusst gewählt: Erst werden Daten beschrieben, dann wird gefragt, woher der Zufall kommt (datengenerierender Prozess). Die Kapitel 4 bis 6 zeigen drei Wege, daraus Schlüsse zu ziehen (Tests, Maximum Likelihood, Bayes); danach folgen die Regressionsmodelle, Kausalität, maschinelles Lernen und Versuchsplanung.

Jedes Kapitel beginnt mit einer kurzen Einleitung („Motivation:“), die an das vorherige Kapitel anschließt, und einem Überblickskasten („In diesem Kapitel geht es darum,“). Es endet mit einer Zusammenfassung („Das Wichtigste in Kürze“) und Übungsfragen; die Lösungen stehen in kleiner Schrift direkt unter den Fragen. Ausnahme ist die Schlussbetrachtung: Sie fasst das Skript zusammen und hat statt Überblickskasten, Zusammenfassung und Übungsfragen kapitelübergreifende Fallaufgaben.

Mit ⋆ markierte Abschnitte und Übungsfragen sind Vertiefungen, die für das Übrige nicht nötig sind. Was klausurrelevant ist, legt allein die Vorlesung fest.
