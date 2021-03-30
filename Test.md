# Test verslag

Lijst met browsers gebruikt voor het testen:

* [Browsers](#browsers)
	* [Firefox 86.0.1](#firefox)
	* [Brave 1.22.67 (Chromium 89)](#brave)
* [Mobile](#mobile)
	* [iOS Safari 9 (iPod Touch 5)](#ios-safari-9)
	* [Mobile firefox (LG)](#mobile-firefox)

## Browsers

Voor het testen op de browsers heb ik gebruik gemaakt van Firefox en Brave als Chromium en Non-Chromium browsers. Mijn verwachting is dat bij deze browsers bijna alles werkt.

### Firefox

Als eerst heb ik de website getest in Firefox versie 86.0.1. Deze browser heb ik ook gebruikt voor het maken van de website.

![Homepage website Polly on Firefox](https://github.com/qiubee/access-for-all/blob/master/assignments/opd-3/test/firefox/firefox-1-home.png)

De donkere-modus van de website werkt en wordt ondersteund in Firefox. Het ziet er precies hetzelfde uit als hoe ik het had ontworpen. De zoekfunctie werkt, ook zonder JavaScript.

Daarna ben ik het Creator (Admin) gedeelte gaan testen.

#### Creator (Admin)

![](https://github.com/qiubee/access-for-all/blob/master/assignments/opd-3/test/firefox/firefox-2-creator-overview.png)

Op de Creator (of Admin)-pagina heb ik getest of je een poll kunt maken. Ik heb op *Maak een poll* gedrukt en heb een nieuwe poll aan kunnen maken. Ook het toevoegen van de vraag heb ik zonder problemen kunnen doen.

Toen ik weer op dezelfde pagina terug kwam zag ik de poll.

![](https://github.com/qiubee/access-for-all/blob/master/assignments/opd-3/test/firefox/firefox-6-active-polls.png)

Ik kon de poll starten en zag en op de knop *update poll* klikken om de poll te updaten en de nieuwe antwoorden te zien. Ook kon ik de poll stoppen en bewerken. Te zien is dat het stemmen werkt.

#### Gebruiker

Hier test ik het gebruikersgedeelte van de website. Ik heb eerst een nieuw gebruikers-account gecreeerd en toen kwam ik bij de gebruikerspagina uit.

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/firefox/firefox-3-user-overview.png)

Te zien is, is dat er een nieuwe poll live is. De poll die ik heb gemaakt als Creator. Ik ging naar de poll pagina om mee te doen.

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/firefox/firefox-4-user-vote.png)

De poll-pagina ziet er nog simpel uit, maar het werkt. Nadat ik een stem had uitgebracht werd de poll geupdate.

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/firefox/firefox-5-vote-confirmed.png)

Nu kan ik de poll updaten om te kijken of wat anderen vinden.

#### Conclusie

Uiteindelijk bleek alles te werken. De core-functionaliteit werkt en ook de CSS en JavaScript werkte prima.

### Brave

Als tweede test heb ik de Brave-browsers gebruikt. Deze browser maakt gebruik van Chromium en mijn verwachting is, is dat het ongeveer hetzelfde eruit zal zien en werkt als in Firefox.

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/brave/brave-1-home.png)

Als eerst werkt de donkere-modus ook in Brave. Het ziet er hetzelfde uit als in Firefox, behalve het input-veld. Die is standaard kleiner dan in Firefox, maar dat is de browser-standaard.

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/brave/brave-2-creator-overview.png)

Daarna heb ik weer ingelogd als Creator en ben naar de Creator-pagina gegaan (of Admin)-pagina. De poll die ik in Firefox had gemaakt heb ik verwijdert.

De pagina ziet er hetzelfde uit als in Firefox en het werkt ook hetzelfde als in Firefox. Ik kon namelijk weer een poll maken zoals ik ook in Firefox deed. Het enige dat anders was, waren de input velden. Die waren kleiner dan in Firefox en zagen er anders uit. Dit komt omdat ik de input velden niet heb gestyled.

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/brave/brave-3-new-poll.png
)

Nadat ik een poll had aangemaakt, zag ik op de Creator-pagina de poll en kon ik het starten. Dit zag er hetzelfde uit als in Firefox en werkte ook hetzelfde. Ik heb de poll gestart en de pagina werd geupdate.

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/brave/brave-7-active-polls.png)

De poll is nu live en ziet er ook uit als in Firefox.

#### Gebruiker

Hier test ik het gebruikersgedeelte van de website. Ik heb opnieuw ingelogd en kwam weer op de gebruikerspagina.

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/brave/brave-4-user-overview.png)

De pagina ziet er bijna hetzelfde uit als in Firefox. Het enige dat weer anders is, is het zoek-veld. Voor de rest ziet en werkt het hetzelfde als in Firefox.

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/brave/brave-5-user-vote.png)

Toen ben ik naar de nieuwe poll gegaan. Het werkt hetzelfde als in Firefox, alleen zijn de radio-buttons iets anders als je het geselecteerd hebt. Het heeft namelijk ook een blauwe binnenkant.

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/brave/brave-6-vote-confirmed.png)

Na gestemd te hebben, zie ik wat ik heb gestemd en wat anderen hebben gestemd.

#### Conclusie

In Brave werkt ook de donkere-modus en de core-functionaliteiten. Het enige dat anders is, zijn de input-velden. Die zijn in Brave kleiner en bij de radio-buttons hebben ze een blauwe binnenkant.

## Mobile

Naast de browsers op PC heb ik ook getest op mobiele browsers. Eerst heb ik getest op een iPod Touch 5e generatie op iOS Safari 9. Daarna heb ik getest op een LG Android op Firefox.

### iOS Safari 9

Voor de iOS Safari heb ik getest op een iPod Touch 5 op versie 9.0. Ik verwacht dat de website er nogal anders uit gaat zien, met een minder goede ondersteuning voor moderne features.

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/iOS-Safari/ios-safari-1-home.PNG)

Het eerste wat anders is dan bij de browsers op PC is dat het zoek-veld en zoek-knop er anders uit zien. Ook wordt de donkere-modus van CSS niet ondersteund en valt het terug op de normale styling. Wel werkt de zoekfunctie. Het enige dat wel anders moet is de zoek-knop. Die is niet goed qua contrast.

#### Creator (Admin)

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/iOS-Safari/ios-safari-2-creator-overview.PNG)

Daarna ben ik gaan inloggen als Creator en zag ik dat het er nog goed uitziet qua leesbaarheid. Wel zie ik dat de *drop-shadow* niet werkt bij de knoppen, waarschijnlijk omdat het *filter* niet ondersteund. Maar dat maakt gelukkig niet veel uit.

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/iOS-Safari/ios-safari-3-new-poll.PNG)

Daarna heb ik weer een nieuwe poll aangemaakt met een nog niet optimale gebruikerservaring. Dit komt omdat de input-velden nog niet gestyled zijn en terug valt op de browser-styling. Daardoor zijn de input-velden en knoppen nogal klein, wat niet optimaal is. Wel werkt de core-functionaliteit prima.

Terug op de Creator-pagina ziet het er wel goed uit. De poll ziet er goed uit qua leesbaarheid. Het enige dat niet optimaal is, maar een detail is, is dat de *drop-shadow* van de knoppen niet werkt, wat de affordance iets minder maakt.

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/iOS-Safari/ios-safari-7-active-polls.PNG)

Ik heb de poll gestart en de poll is nu live. Wat mij opvalt is dat *animations* wordt ondersteund en er bij live het rondje verdwijnt en terugkomt. Verder zie ik geen andere problemen.

#### Gebruiker

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/iOS-Safari/ios-safari-4-user-overview.PNG)

Als gebruiker zie ik dat er een nieuwe poll is. Maar hier is het weer het zoek-veld en de zoek-knop die niet optimaal zijn. Verder kan ik naar de poll toe om mee te doen.

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/iOS-Safari/ios-safari-5-user-vote.PNG)

Op de poll-pagina kan ik stemmen en zie ik de standaard styling van de browser voor de knoppen. En hier ook weer de knop die niet goed leesbaar is.

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/iOS-Safari/ios-safari-6-vote-confirmed.PNG)

Na te hebben gestemd zie ik mijn antwoord en wat anderen gestemd hebben.

#### Conclusie

Op iOS Safari 9 zijn de knoppen niet goed leesbaar en zijn de invoer-velden nogal klein. Het ondersteund geen *CSS filters* maar wel *CSS animations*, wat mij nog verraste.

### Mobile Firefox

Als laatst heb ik getest op een LG Android met een mobiele versie van Firefox. Dit was nogal een oude telefoon, omdat het een klein scherm had en nogal traag was.

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/mobile-firefox/mobile-firefox-1-home.png)

Het eerst wat ik zie is dat de zoek-knop er wel goed uitziet qua leesbaarheid. Wel is het zoek-veld weer browser-standaard. Ik weet het niet zeker maar volgens mij worden CSS variabelen ondersteund. Maar de donkere-modus wordt niet ondersteund.

#### Creator (Admin)

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/mobile-firefox/mobile-firefox-2-creator-overview.png)

Ik ben weer ingelogd als Creator en de laatste poll verwijdert. Wat mij nogal verrast is dat het toch CSS variabelen en *filter* ondersteund.

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/mobile-firefox/mobile-firefox-3-new-poll.png)

De nieuwe poll die ik heb aangemaakt ziet er hetzelfde uit als bij de browsers.

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/mobile-firefox/mobile-firefox-7-active-polls.png)

Hier zie ik weer dat *animations* wordt ondersteund. Het rondje bij **Live** verdwijnt en verschijnt weer. 

#### Gebruiker

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/mobile-firefox/mobile-firefox-4-user-overview.png)

Op de gebruikerspagina ziet alles er prima uit. Ik zie geen problemen.

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/mobile-firefox/mobile-firefox-5-user-vote.png)

De poll-pagina ziet er prima uit en de standaard styling voor de radio-buttons worden gebruikt.

![](https://github.com/qiubee/access-for-all/tree/master/assignments/opd-3/test/mobile-firefox/mobile-firefox-6-vote-confirmed.png)

Ik zie wat ik heb geantwoord en wat anderen hebben geantwoord.

#### Conclusie

Het valt mij op de de mobiele versie van firefox op deze telefoon best modern is, ookal is het zo'n kleine telefoon.