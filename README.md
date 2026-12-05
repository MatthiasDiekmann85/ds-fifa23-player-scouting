# FIFA 23 – Spielerprofile im Scouting vergleichen

Öffne `presentation/tableau/FIFA_Mini_Project.twbx` in Tableau. Die Arbeitsmappe enthält die Story, den Datenextrakt und die eingebetteten Grafiken.

Wie lässt sich für das Scouting eine Vergleichsgruppe bilden, wenn ein Datensatz Spieler aus **161 Nationen** mit mehr als 40 Attributen beschreibt? Die Tableau-Story nutzt die FIFA-23-Daten, um von einem Überblick zu gezielten Vergleichen zu gelangen.

## Tempo und Marktwert

Ein Boxplot ordnet die Spieler nach Marktwert in Gruppen von jeweils zehn Millionen Euro und zeigt für jede Gruppe die Verteilung der Sprintgeschwindigkeit. Damit lässt sich ablesen, wie schnell der mittlere Spieler einer Preisgruppe ist und wie weit die Werte innerhalb der Gruppe streuen. Ein einzelner schneller Spieler sagt wenig über die ganze Gruppe aus.

## Vom Land zum Spielerprofil

Auf der interaktiven Karte lässt sich das Spielerattribut wechseln. Ein weiteres Diagramm stellt die aktuelle Gesamtbewertung dem Potenzial gegenüber und erlaubt die Auswahl eines Landes. Für das Scouting beantworten die Ansichten unterschiedliche Fragen: Welche Länder fallen bei einem Attribut auf, und welche einzelnen Spieler haben Spielraum zwischen ihrem aktuellen Rating und ihrem Potenzial?

Die Bewertungen und Potenziale stammen aus FIFA 23. Sie beschreiben die Spieler im Spiel zum damaligen Datenstand.

Im privaten GitHub-Repository liegen die Fallstudie, die Vorschau und die Projektgrafiken. Die Tableau-Arbeitsmappe einschließlich Datenextrakt sowie die Kurs- und Bewertungsunterlagen werden lokal aufbewahrt.

## Lokale Projektstruktur

| Ordner | Inhalt |
|---|---|
| `presentation/tableau/` | Vollständige Story in `FIFA_Mini_Project.twbx`, einschließlich Datenextrakt und eingebetteter Grafiken. |
| `presentation/assets/` | Sieben Grafiken und Logos aus dem Projekt. |
| `data/extracts/` | `fifa23.hyper`, eine separate Kopie des in der finalen Arbeitsmappe gespeicherten Tableau-Datenextrakts. |
| `results/figures/` | Unveränderte Vorschau der Länderkarte aus der Arbeitsmappe. |
| `docs/assignment/` | Beide Teile der Kursaufgabe als PowerPoint-Dateien. |
| `docs/assessment/` | Persönlicher Bewertungsexport. |
