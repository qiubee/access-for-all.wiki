# Understanding Progressive Enhancement - Aaron Gustafson

Graceful degradation komt uit wereld van de inginieurs met als concept, in de kern, het geven van de beste ervaring voor de modernste browsers met weinig oog voor degene met oude browsers. In 2003 gaven Steve Champeon en Nick Finck een presentatie waar ze een nieuw invalshoek bedachten voor web development genaamd **progressive enhancement**. Beide verschillen implementatie. De sleutel is waar de focus ligt en hoe dit het werk beinvloed.

## Het Graceful degredation perspectief

Graceful degredation focust op het bouwen van websites voor de meeste moderne browsers. Het testen in browsers werd in het laatste deel van het ontwerpproces gedaan en alleen in de grotere browsers. Met deze focus zijn oudere browsers slecht ondersteund en haalde ze een matige ervaring. Kleine aanpassingen om problemen te verhelpen waren alleen besteed voor een bepaalde browser, omdat ze niet keken naar het grote probleem.

## Het progressive enhancement perspectief

Progressive enhancement focust op de content. De content is de reden waarom websites bestaan. Sommige websites verspreiden het, sommige verzamelen het, sommige vragen erom, sommigen manipuleren het en andere doen het allemaal.

## Hoe werkt het?

Het is simpel: begin vanaf de content. De content vormt een solide basis waar je lagen aan toevoegd. Denk aan een M&M. Begin met de content, rijk semantische opmaak in HTML. Daaroverheen heb je een laag van mooie CSS en als laatst heb je JavaScript waarmee je mooie interacties mee maakt. En met deze manier denk je in verschillende lagen en heb je een directe **scheiding**. 

Maak de opmaak zo dat het alle details omvat en dat het een basis ervaring vormt. Daarna kun je met CSS een goede vormgeving maken. Maar, let op! Niet alle functies werken voor iedereen. Sommige CSS functies worden niet ondersteund door oudere browsers. En als laatst kun je interacties toevoegen met JavaScript, waarbij je de content kunt manipuleren en ermee kan interacteren. Met JavaScript kun je een echte ervaring scheppen.

[**Bron**](https://alistapart.com/article/understandingprogressiveenhancement)