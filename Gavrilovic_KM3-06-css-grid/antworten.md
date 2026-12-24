# KM3-06 · CSS Grid · Jetzt du!

Stefan Gavrilovic · 3CAIF

## 1. Welche Zellen sind belegt?

Ein X markiert eine belegte Zelle. Die Zahlen in der CSS-Regel geben die Rasterlinien an. Das Element endet direkt vor der Endlinie.

**Variante A** mit `grid-column: 2 / 4` und `grid-row: 1 / 3`

| Zeile | Spalte 1 | Spalte 2 | Spalte 3 | Spalte 4 |
|:-----:|:--------:|:--------:|:--------:|:--------:|
| 1 | | X | X | |
| 2 | | X | X | |
| 3 | | | | |

In den ersten beiden Zeilen sind die Spalten 2 und 3 belegt. Das ergibt **2 × 2 = 4 Zellen**.

**Variante B** mit `grid-column: 2 / 5` und `grid-row: 1 / 3`

| Zeile | Spalte 1 | Spalte 2 | Spalte 3 | Spalte 4 |
|:-----:|:--------:|:--------:|:--------:|:--------:|
| 1 | | X | X | X |
| 2 | | X | X | X |
| 3 | | | | |

Die Linie 5 ist der rechte Rand des Rasters. Jetzt kommt in beiden Zeilen die vierte Spalte dazu. Das ergibt **3 × 2 = 6 Zellen**.

## 2. Wie viele Spalten entstehen?

Bei `repeat(auto-fit, minmax(150px, 1fr))` braucht jede Spalte mindestens 150 px. Zwischen zwei Spalten liegen 10 px Abstand. Ich rechne mit der verfügbaren Rasterbreite und genügend Elementen, um alle Spalten zu belegen.

| Rasterbreite | So viele Spalten passen | Eine weitere wäre zu breit | Breite je Spalte |
|---|---|---|---|
| 700 px | 4 × 150 + 3 × 10 = 630 px | 5 × 150 + 4 × 10 = 790 px | (700 − 30) ÷ 4 = **167,5 px** |
| 500 px | 3 × 150 + 2 × 10 = 470 px | 4 × 150 + 3 × 10 = 630 px | (500 − 20) ÷ 3 = **160 px** |

Vier Spalten haben nur drei Zwischenräume. Nach Abzug der Abstände verteilt `1fr` den Platz gleichmäßig auf die vier bzw. drei Spalten.

## 3. Termine-Seite (Beispiel 1)

Die Seite verwendet zwei Raster. Das äußere Raster legt die vier Seitenbereiche fest. Das innere Raster ordnet die Termine an. Mit `align-content: start` bleiben die Kartenreihen oben, auch wenn darunter noch Platz ist.

| Anforderung | Umsetzung in style.css |
|---|---|
| Container wird ein Raster | `display: grid` |
| Zwei Spalten, links 12rem | `grid-template-columns: 12rem 1fr` |
| Bereiche im CSS zeichnen | `grid-template-areas` |
| Kopf über beide Spalten | `"kopf kopf"` in der ersten Zeile und `grid-area: kopf` im Header |
| Abstand zwischen den Zellen | `gap: 1rem` |
| Fuß bleibt unten | `min-height: 100dvh` und `grid-template-rows: auto 1fr auto` |
| Spaltenzahl folgt der Breite | `grid-template-columns: repeat(auto-fit, minmax(14rem, 1fr))` |
| Karten beginnen oben | `align-content: start` bei `.termine` |
| Preis klebt unten in der Karte | `display: flex` und `flex-direction: column` auf der Karte, `margin-top: auto` beim Preis |
| Unter 720 px alles untereinander | `@media (width < 720px)` mit `grid-template-columns: 1fr` und vier einzelnen Bereichen |

Der Selektor `.karte:last-child` gibt nur dem letzten Termin in Salzburg einen violetten Rahmen.

**Kontrolle im Browser**

Die beiden Skizzen und die berechneten Spaltenbreiten stimmen mit der Darstellung in Chromium überein. Bei 400 px stehen Kopf, Tourplan, Termine und Fuß untereinander. Nach 16 px Rand auf jeder Seite bleiben 368 px für eine Karte. Alle vier Karten stehen einzeln untereinander, ohne dass man seitlich scrollen muss. Bei 720 px steht der Tourplan wieder links neben den Terminen.
