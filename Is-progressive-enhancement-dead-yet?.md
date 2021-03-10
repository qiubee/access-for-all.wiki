# Is progressive enhancement dead yet? - Heydon Pickering

Er zijn veel misverstanden over Progressive Enhancement. Wat is het niet?

* Het is geen NPM pakketje
* Het is geen `<noscript>` element met *Please enable JavaScript*
* De HTML eerst renderen op de server en dan in de browser renderen d.m.v hydratie (Heel veel JavaScript)

## Wat is het wel?

Progressive Enhancement is de methode waarbij een feature werkt op basis van ondersteuning en niet de basis aantast. Het kan progressief worden toegepast.

Een voorbeeld is een *masonry-layout*. Hierbij wordt de ruimte onder een grid weggehaald. Met CSS kun je kijken of een feature, zoals een masonry-layout wordt ondersteund. Maar daarvoor heb je altijd een basis layout die zal werken, zelfs als de masonry-layout niet wordt ondersteund.

Ook het niet gebruik maken van een enhancement dat eigenlijk geen enhancement is en het overlaten aan de browser heet **unprogressive nonenhancement**.

[**Bron**](https://briefs.video/videos/is-progressive-enhancement-dead-yet/)