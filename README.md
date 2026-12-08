# FIFA 23 – Spielerprofile im Scouting vergleichen

[Interaktive Scouting-Story auf Tableau Public öffnen](https://public.tableau.com/app/profile/matthias.diekmann/viz/Fifa23_Data/Story1)

Wie schnell sind Spieler in derselben Preisklasse? Und bei welchen Spielern liegt das Potenzial deutlich über der aktuellen Bewertung? Für diese Fragen habe ich in Tableau die Profile von **18.446 Spielern aus 161 Nationen** verglichen. Der Datensatz beschreibt jeden Spieler mit mehr als 40 Attributen.

## Tempo und Marktwert

Für den Vergleich habe ich die Spieler nach ihrem Marktwert in Preisklassen von jeweils zehn Millionen Euro eingeteilt. Der Boxplot zeigt die Sprintgeschwindigkeit je Preisklasse. Der Strich in jeder Box markiert den Median. So lässt sich ablesen, welches Tempo für die jeweilige Gruppe typisch ist und wie weit die Werte auseinanderliegen.

## Vom Land zum Spielerprofil

Auf der Karte kannst du ein Spielerattribut auswählen und die Länder vergleichen. Im Diagramm zur Spielerentwicklung kannst du die Auswahl auf ein Land eingrenzen. Dort siehst du für einzelne Spieler die aktuelle Gesamtbewertung und das Potenzial laut FIFA 23. Ein großer Abstand zwischen den beiden Werten macht ein Profil für einen genaueren Blick interessant.

[![Interaktive Länderkarte mit auswählbaren Spielerattributen](results/figures/scouting.png)](https://public.tableau.com/app/profile/matthias.diekmann/viz/Fifa23_Data/Story1)

## Datenquelle und eigene Auswertung

Für die Analyse habe ich `FIFA_23_Dataset.csv` verwendet. Marktwert, Bewertung und Potenzial beziehen sich auf die Spieler im Videospiel FIFA 23. Eine öffentlich verfügbare Vergleichsfassung ist der [FIFA 23 Complete Player Dataset auf Kaggle](https://www.kaggle.com/datasets/cashncarry/fifa-23-complete-player-dataset).

Die verlinkte Story lässt sich direkt im Browser bedienen. Für eine eigene Auswertung speicherst du die CSV lokal und öffnest sie in Tableau über **Verbinden → Textdatei**. Spalten und Werte der Kaggle-Fassung können von meiner Datei abweichen.
