# FIFA 23 – Spielerprofile im Scouting vergleichen

[Interaktive FIFA-23-Story auf Tableau Public öffnen](https://public.tableau.com/app/profile/matthias.diekmann/viz/Fifa23_Data/Story1)

Wie lässt sich für das Scouting eine Vergleichsgruppe bilden, wenn ein Datensatz Spieler aus **161 Nationen** mit mehr als 40 Attributen beschreibt? Die Tableau-Story nutzt die FIFA-23-Daten, um von einem Überblick zu gezielten Vergleichen zu gelangen.

## Tempo und Marktwert

Ein Boxplot ordnet die Spieler nach Marktwert in Gruppen von jeweils zehn Millionen Euro und zeigt für jede Gruppe die Verteilung der Sprintgeschwindigkeit. Damit lässt sich ablesen, wie schnell der mittlere Spieler einer Preisgruppe ist und wie weit die Werte innerhalb der Gruppe streuen. Ein einzelner schneller Spieler sagt wenig über die ganze Gruppe aus.

## Vom Land zum Spielerprofil

Auf der interaktiven Karte lässt sich das Spielerattribut wechseln. Ein weiteres Diagramm stellt die aktuelle Gesamtbewertung dem Potenzial gegenüber und erlaubt die Auswahl eines Landes. Für das Scouting beantworten die Ansichten unterschiedliche Fragen: Welche Länder fallen bei einem Attribut auf, und welche einzelnen Spieler haben Spielraum zwischen ihrem aktuellen Rating und ihrem Potenzial?

## Datenquelle

Im Kurs *Basic and Advanced Tableau* wurden die FIFA-23-Spielerdaten als `FIFA_23_Dataset.csv` bereitgestellt. Die Kursfassung enthält 18.446 Spieler aus 161 Nationen. Eine eng verwandte öffentliche Vergleichsfassung ist der [FIFA 23 Complete Player Dataset auf Kaggle](https://www.kaggle.com/datasets/cashncarry/fifa-23-complete-player-dataset).

Die Bewertungen und Potenziale stammen aus FIFA 23. Sie beschreiben die Spieler im Spiel zum damaligen Datenstand.

## Analyse nachvollziehen

Öffne die [Scouting-Story](https://public.tableau.com/app/profile/matthias.diekmann/viz/Fifa23_Data/Story1), wähle auf der Karte ein Spielerattribut und vergleiche die Länder. Wähle anschließend im Diagramm zu Gesamtbewertung und Potenzial ein Land, um die Spielerprofile einzugrenzen. Die Story läuft im Browser.

Für eine eigene Analyse mit den Kursdaten: Im Material zu *Basic and Advanced Tableau* liegt `FIFA_23_Dataset.csv` im Ordner `Daten/`. Öffne die Datei in Tableau über **Verbinden → Textdatei**. Für die verlinkte Kaggle-Vergleichsfassung können Spalten und Werte abweichen.

[![Länderkarte der FIFA-23-Story mit Attributauswahl](results/figures/scouting.png)](https://public.tableau.com/app/profile/matthias.diekmann/viz/Fifa23_Data/Story1)
