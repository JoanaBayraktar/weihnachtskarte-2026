# Weihnachtskarte 2026 – Johannes Becher

Digitale Version der Weihnachtskarte als Onepager. Ein Christbaum aus 24 gemalten Kugeln, jede zeigt das älteste Gebäude oder Wahrzeichen einer der 24 Gemeinden im Landkreis Freising. Ein Klick auf eine Kugel öffnet ein Infofenster zum Gebäude.

Die Seite startet mit einer kleinen Intro-Animation: Die Karte wird „per E-Mail zugestellt“, ganz ohne Briefmarke.

## Live

https://joanabayraktar.github.io/weihnachtskarte-2026/

## Aufbau

- `index.html`: die komplette Seite (HTML, CSS, JavaScript, Infotexte)
- `img/k01.webp` bis `img/k24.webp`: die Kugelbilder, in der Reihenfolge der Legende (von der Spitze abwärts, Reihe für Reihe von links nach rechts)
- `fonts/GrueneTypeNeue-Regular.otf`: Akzentschrift für Überschriften

- `fonts/PTSans-Regular.woff`, `fonts/PTSans-Bold.woff`: Fließtext (PT Sans von ParaType, lokal eingebunden, kein Google Fonts)

## Lokal ansehen

```bash
python3 -m http.server 8765
```

Dann http://localhost:8765 im Browser öffnen.

## Schrift

GrueneType Neue © BÜNDNIS 90/DIE GRÜNEN. Es gelten die Lizenzbedingungen unter https://www.gruene.de/service/schriftlizenzbedingungen
