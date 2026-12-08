# FIFA 23 – Spielerprofile im Scouting vergleichen

[Interaktive Scouting-Story auf Tableau Public öffnen](https://public.tableau.com/app/profile/matthias.diekmann/viz/Fifa23_Data/Story1)

Wie schnell sind Spieler in derselben Preisklasse? Und bei welchen Spielern liegt das Potenzial deutlich über der aktuellen Bewertung? Für diese Fragen habe ich in Tableau die Profile von **18.446 Spielern aus 161 Nationen** verglichen. Der Datensatz beschreibt jeden Spieler mit mehr als 40 Attributen.

## Welche Vergleiche die Story ermöglicht

Im interaktiven Dashboard habe ich drei Ansichten zusammengeführt. Der Vereinsvergleich zeigt die durchschnittliche Gesamtbewertung je Club. In der zweiten Ansicht lässt sich für einzelne Spieler die heutige Bewertung im Spiel mit ihrem Entwicklungspotenzial vergleichen. Die dritte Ansicht setzt Gehalt und Gesamtbewertung zueinander in Beziehung.

Für eine erste Auswahl würde ich das Streudiagramm zu Bewertung und Potenzial öffnen und auf ein Land eingrenzen. Zwei Spieler mit gleicher Gesamtbewertung können unterschiedlich viel Entwicklungsspielraum haben. Im Gehaltsdiagramm lässt sich anschließend prüfen, wie die Gehälter bei vergleichbaren Bewertungen streuen. Damit beantwortet jede Ansicht eine andere Frage zur Kaderplanung.

## Tempo und Marktwert

Für den Vergleich habe ich die Spieler nach ihrem Marktwert in Preisklassen von jeweils zehn Millionen Euro eingeteilt. Der Boxplot zeigt die Sprintgeschwindigkeit je Preisklasse. Der Strich in jeder Box markiert den Median. So lässt sich ablesen, welches Tempo für die jeweilige Gruppe typisch ist und wie weit die Werte auseinanderliegen.

## Vom Land zum Spielerprofil

Auf der Karte kannst du ein Spielerattribut auswählen und die Länder vergleichen. Im Diagramm zur Spielerentwicklung kannst du die Auswahl auf ein Land eingrenzen. Dort siehst du für einzelne Spieler die aktuelle Gesamtbewertung und das Potenzial laut FIFA 23. Ein großer Abstand zwischen den beiden Werten macht ein Profil für einen genaueren Blick interessant.

[![Interaktive Länderkarte mit auswählbaren Spielerattributen](results/figures/scouting.png)](https://public.tableau.com/app/profile/matthias.diekmann/viz/Fifa23_Data/Story1)

## Datenquelle und eigene Auswertung

Für die Analyse habe ich `FIFA_23_Dataset.csv` verwendet. Marktwert, Bewertung und Potenzial beziehen sich auf die Spieler im Videospiel FIFA 23. Eine öffentlich verfügbare Vergleichsfassung ist der [FIFA 23 Complete Player Dataset auf Kaggle](https://www.kaggle.com/datasets/cashncarry/fifa-23-complete-player-dataset).

Die verlinkte Story lässt sich direkt im Browser bedienen. Für eine eigene Auswertung speicherst du die CSV lokal und öffnest sie in Tableau über **Verbinden → Textdatei**. Spalten und Werte der Kaggle-Fassung können von meiner Datei abweichen.

## Orientierung im Projekt

| Material | Was sich damit nachvollziehen lässt |
|---|---|
| [Tableau-Story](https://public.tableau.com/app/profile/matthias.diekmann/viz/Fifa23_Data/Story1) | Die fünf Stationen führen von der Scouting-Frage über das interaktive Dashboard und die Länderkarte zum Fazit. |
| [Vorschau der Länderkarte](results/figures/scouting.png) | Die Originalansicht zeigt die Attributauswahl auf der Karte. |
| [Präsentationsgrafiken](presentation/assets/) | Hier liegen unter anderem die Grafiken zu Spielern, Ländern und Vereinen aus der Präsentation. |
