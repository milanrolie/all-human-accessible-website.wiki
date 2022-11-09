# All human accessible website

Welkom in mijn wiki van de leertaak: "Ontwerp en maak voor een opdrachtgever een component/pagina/site WCAG proof"
In de vorige opdracht heb ik dit toegepast op de website van Tivoli Vredenburg deze audit is [hier](https://github.com/milanrolie/all-human-wcag-audit/wiki/Accessibility-report-TivoliVredenburg) te zien.

In deze wiki neem ik je mee door het proces wat ik in de afgelopen twee weken door ben gelopen. Er moest veel gebeuren...

Voor deze sprint hadden Thomas en ik alleen nog een mobiele versie van het project. Deze sprint hebben wij de tijd genomen om onze mobile web app uit te breiden naar een desktop versie. 

## Analyseren

<img width="893" alt="image" src="https://user-images.githubusercontent.com/112857190/200811371-c887a28a-6efe-4d7a-98a8-b68e4df80b70.png">

Zoals hierboven te zien is moest er veel gebeuren aan de toegankelijkheid van onze website. Het rapport was verreweg het slechts van alles wat ik in de afgelopen weken gezien heb. Dit was daarom een leuke uitdaging. Door alle errors van lighthouse te analyseren hebben Thomas en ik een taakverdeling gemaakt om alle problemen te tackelen. 

Wij hebben zelf ook de website getest door er handmatig doorheen te gaan. Wat ik zelf had ondervonden is dat met tab door de website heen gaan onmogelijk was. Hier heb ik later een oplossing voor gevonden. Hierdoor wekt het ook veel beter met een screenreader. 

## Ontwerpen

Het ontwerpen van de desktop versie was een leuke uitdaging. Thomas en ik zaten snel op een lijn, we hebben samen wat inspiratie opgezocht op internet om de eerste stappen te kunnen zetten naar een schets. Hierna hebben wij allebei schetsen gemaakt om de desktop pagina te realiseren. Omdat wij ons pagina zien als "web applicatie" hebben wij gekozen om de body kleiner te maken zodat het meer functioneert als app. 

Thomas en ik wilde graag alle functionaliteiten van de mobiele versie doorvertalen naar de desktop versie. Omdat je op een desktop versie meer ruimte hebt om te ontwerpen wilden wij er voor zorgen dat alles eigenlijk in een oogopslag te zien was. Wij hebben inspiratie gekregen van Google en Apple maps. 

De huisstijl van Coding the Curbs is goed terug te zien in de kleuren, lettertypes en vormen. Iskander (het contactpersoon van CTC) was enorm tevreden met het uiterlijk van de applicaties na het tweede feedback moment met de opdrachtgever. 

## Bouwen

De uitdaging was groot voor het coderen van de desktop versie. Omdat wij met mobiel zijn begonnen en nog niet veel ervaring hebben met het schrijven van code waren de HTML en CSS een ongeorganiseerde boel regels geworden. Dit betekende dat als wij een goede desktop versie wilden maken dat eerst de code netter moest. Hierbij hebben wij @mediaqueries toegevoegd en ook alle overbodige code verwijderd. 

Gelukkig waren de problemen in de code redelijk snel opgelost waardoor wij aan de slag konden met de desktop versie. Thomas is deze sprint heel erg druk bezig geweest met Javascript en het inladen van data vanuit een Json bestand. Dit vond ik persoonlijk nog erg lastig. Hij heeft mij alles uitgelegd waardoor ik gelukkig nu weet hoe het werkt. Zelf ben ik mij vooral gaan focussen op echt een tof ontwerp neerzetten. Door veel te googelen heb ik gevonden hoe je een glazen achterkant maakt op een kaartje. Dit heb ik online erg veel voorbij zien komen dus ik vond het leuk dit zelf ook toe te passen.   `backdrop-filter: blur(5.1px);`
  `-webkit-backdrop-filter: blur(5.1px);`

<img width="210" alt="image" src="https://user-images.githubusercontent.com/112857190/200818160-d4e07a0b-c9ca-4c21-9d23-8e1462488d6f.png">


### Accessibility 

Door code aan te passen hebben wij de score van onze pagina verhoogd naar 98%. Dit hebben wij gedaan door alt tags toe te voegen, contrast van tekst te verbeteren en van divjes buttons te maken. Doordat de divjes buttons zijn geworden kun je er nu ook door middel van tab doorheen. Wat wij nog moeten aanpassen zijn de lettertype, de letters zijn op veel plekken te klein waardoor het niet goed leesbaar is. Dit is iets dat wij mee nemen in de volgende sprint. Je kunt nu zonder muis de volledige website gebruiken.

## Testen
Er zijn veel gastsprekers langsgekomen om hun verhaal te delen met ons. Hier heb onwijs veel van geleerd omdat ik in eerste instantie geen idee had voor wie ik mijn website accessible maakte. Door technieken te ontdekken heb ik websites kunnen testen. Ook heb ik tests gedaan met echte mensen waar je uiteindelijk toch het meeste informatie van krijgt. 


## Integreren

Zoals gewoonlijk staat alles op GitHub. Met behulp van GitHub pages kan je de website openbaar maken. Thomas en ik kunnen ons werk ook combineren en samenvoegen doormiddel van GitHub desktop. Dit scheelt tijd en werk en is enorm handig. De versie beheer is ook van pas gekomen. Ik heb samen met Thomas de website een keer helemaal kapot gemaakt. Gelukkig worden alle versies bewaard en kan je makkelijk terug naar een oude versie waar alles het nog gewoon doet.

