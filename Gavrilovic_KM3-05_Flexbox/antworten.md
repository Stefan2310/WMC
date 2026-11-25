# KM3-05 – Flexbox, schriftliche Antworten

Name: Stefan Gavrilovic  
Klasse: 3CAIF

## Beispiel 1 – Der Merch-Stand

**a)** `margin-left: auto` bei `.links` schiebt die Navigation nach rechts, weil der freie Platz links davon verwendet wird. `align-items: center` zentriert die Elemente senkrecht. `gap` setzt die Abstände.

**b)** Das Bild erhält `flex: 0 0 14rem` und `aspect-ratio: 1`. Es bleibt quadratisch und 14rem breit. Mit `flex: 1 1 18rem` nutzt der Text den restlichen Platz. `align-items: center` richtet beides mittig aus.

**c)** `display: flex` und `flex-wrap: wrap` ordnen die Karten nebeneinander an und erlauben Umbruch. `flex: 1 1 14rem` gibt jeder Karte eine Wunschbreite und erlaubt gleichmäßiges Wachsen. `align-items: stretch` ist Standard und sorgt innerhalb einer Flex-Zeile für gleiche Höhen. Jede Karte hat `flex-direction: column`; `margin-top: auto` schiebt den Preis nach unten. `justify-content: space-between` schiebt das Badge nach rechts.

**d)** Unter 700px wird der Hero mit `flex-direction: column` untereinander angeordnet. Das Bild erhält `aspect-ratio: 16 / 9`. Die Kopfleiste kann mit `flex-wrap: wrap` umbrechen. Die Produktkarten umbrechen bereits durch ihre Flex-Einstellungen, ohne eigene Media Query. Bei 400px soll eine Karte pro Zeile erscheinen und nichts überlaufen.

**e) Eigenschaftentabelle**

| Anforderung | Eigenschaft |
|---|---|
| Kinder bilden eine Leiste | `display: flex` |
| Gleiche Abstände, nichts außen | `gap` |
| Gleiche Höhe der Karten | `align-items: stretch` (Standard) |
| Karten wachsen gleichmäßig | `flex: 1 1 14rem` |
| Preis klebt unten | `flex-direction: column` und `margin-top: auto` |
| Badge steht rechts | `justify-content: space-between` in `.karte-kopf` |
| Navigation rutscht nach rechts | `margin-left: auto` |
| Unter 700px untereinander | `@media (max-width: 700px)` und `flex-direction: column` |

Die Umsetzung liegt in `index.html` und `style.css`.

## Beispiel 2 – Selbsttest

**a)** Richtig sind **Aussage 1, 2 und 3**. Aussage 4 ist falsch, weil `flex-basis` immer auf die Hauptachse wirkt. Bei `flex-direction: column` ist das die Höhe und nicht die Breite.

**b) Eigenschaftentabelle**

| Ziel | Eigenschaft |
|---|---|
| Freier Platz zwischen Items, außen keiner | `justify-content: space-between` |
| Alle Karten gleich hoch | `align-items: stretch` |
| Alle Karten wachsen gleichmäßig | `flex: 1` |
| Zweite Karte oben, die anderen mittig | Am Container `align-items: center`, an Karte 2 `align-self: flex-start` |
| Abstand nur zwischen Karten | `gap: 1rem` |
| Ein Element nach rechts | `margin-left: auto` |

**c)** `justify-content: center` richtet bei einer normalen Zeile **waagrecht** aus, nicht senkrecht. Richtig ist:

```css
.leiste {
    display: flex;
    align-items: center;
}
```

## Beispiel 3 – Reiseblog

**a)** Erstens fehlt `flex-wrap: wrap`, deshalb bleiben alle Karten in einer Reihe. Zweitens können die Karten durch die Mindestbreite ihrer Inhalte beziehungsweise Bilder zu breit bleiben. `min-width: 0` und ein mitskalierendes Bild helfen dabei.

**b)** Die Korrektur steht in `beispiel3/reisen.css`: Der Container bekommt `flex-wrap: wrap` und `gap`, die Karten `flex: 1 1 12rem` und `min-width: 0`, die Bilder `width: 100%`. Für höchstens 460px gilt `flex-basis: 100%`, damit jede Karte eine eigene Zeile bekommt. Es wird keine feste Höhe verwendet.

**c)** Die Ticket-Leiste verwendet `display: flex`, `align-items: center` und `gap: 1rem`. `margin-left: auto` beim Preis schiebt Preis und Buchen-Button gemeinsam nach rechts. Die CSS-Regeln sind in `beispiel3/reisen.css` enthalten.

**d)** Besser ist es, die Reihenfolge direkt im HTML richtig anzuordnen. `order` verändert nur die sichtbare Reihenfolge. Tastatur- und Screenreader-Reihenfolge bleiben sonst anders, was die Bedienung erschwert.

---

**Hinweis zur Abgabe:** Die Seiten mit Live Server öffnen und bei 400px sowie 900px Breite kontrollieren. Anschließend die Dateien ins eigene Repository übernehmen und mit `git add .`, `git commit -m "KM3-05 Flexbox"` und `git push` hochladen.
