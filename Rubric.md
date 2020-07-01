## Web app from Scratch


* App structuur en code kwaliteit
    * Dit is iets waar wij niet meer aan toegekomen zijn. Er was niet veel tijd meer voor refactoring en wij hebben uiteindelijk geen functies meer in modules opgedeeld. Dit is uiteindelijk een bewuste keuze geweest omdat dit voor onze opdrachtgever geen meerwaarde zou hebben. Daarom hebben wij ervoor gekozen om de focus te houden op het design van de app

* Data ophalen, manipuleren en tonen
   * Er word data opgehaald uit de Spotify API, waar nodig gemanipuleerd bijvoorbeeld om gerelateerde nummers op te halen, en deze nummers worden ook getoond
* States en routes afhandelen
   * Er zijn verschillende states in de webapplicatie, de routes hadden wij graag nog verder uitgewerkt maar dit was niet het grootste belang voor de opdrachtgever. De opdrachtgever wilde een SPA waarbij alle op een dashboard gebeurd en er verschillende delen van de applicatie geupdate worden, maar alle standaard componenten blijven staan.


## CSS to the rescue

* The student understands the broader scope of CSS
   * Dit is helaas niet meer echt aan bod gekomen. Wat wij hebben gemaakt is uiteindelijk gewoon een website met niet heel veel experimentele css 

* The student understands the progressive enhancement parts of CSS
   * Wij hebben waar nodig cascading gebruikt om de standaard vorm van bijvoorbeeld de buttons te bepalen. Waar het nodig was hebben wij ook gebruik gemaakt van specificity. Dit wel af en toe met de hulp van classes en id's. 

* The student understands the interactive parts of CSS
   * Wij hebben voor het in en uitklappen van bepaalde panels transitions gebruikt die voor een animatie zorgen. Ook hadden wij eerst playlist gemaakt die je dmv een checkbox hack open en dicht kon klappen. Uiteindelijk was die toch niet nodig in de final versie van ons prototype dus hebben wij dit eruit gehaald

* The student has been experimenting

## Progressive Web App

* Je snapt het verschil tussen client side en server side renderen en kan server side rendering toepassen voor het tonen van data uit een API
   * Door het gebruik van AJAX request op de client hebben wij een mix gemaakt van server side en clientside rendering. Er was helaas geen tijd meer om dit compleet progressive te enhancen dus de pagina's werken alsnog niet zonder javascript. Dit is uiteindelijk gewoon niet meer waar de aandacht naartoe is gegaan omdat zoals eerder beschreven de opdrachtgever eigenlijk iets wilde dat ook met clientside javascript opgelost kon worden. Wij hebben ervoor gekozen dit op deze manier aan te pakken omdat wij hier nog wel wat te leren viel voor ons.	

* Je begrijpt hoe een Service Worker werkt en kan deze in jouw applicatie op een nuttige wijze implementeren.
   * Er is een service worker aanwezig in onze applicatie. Deze cashed alle css en client side javascript bestanden die nodig zijn om de applicatie te laten werken. Wij hadden graag meer cashing toegepast zoals het cashen van partials om te kijken of deze geupdate moesten worden door bijvoorbeeld updated data. Hier zijn wij helaas gewoon niet meer aan toegekomen omdat wij de service worker last minute hebben toegevoegd. Deze keuze is uiteindelijk last minute gemaakt omdat ik het idee had dat het toch wel heel waardevol zou zijn voor de opdrachtgever om een PWA te hebben.

* Je begrijpt hoe de critical render path werkt, en hoe je deze kan optimaliseren
  * Er zijn enkel simpele optimalisaties toegevoegd aan de applicatie namelijk het minifyen van client side javascript en css bestanden en gzip compression op de server. Wij hebben pons hier verder niet op gefocust omdat de applicatie meer een proof of concept is waarmee de opdrachtgever kan laten zien hoe de applicatie eruit zal komen te zien en hoe deze ongeveer werkt. Er zullen geen daadwerkelijke klanten op deze versie komen kijken.

## Browser Technologies

* Toegankelijkheid: De user experience is goed
  * Er is geen rekening gehouden met mensen die kleurenblind zijn. De website kan met tab bediend worden maar is hier niet voor geoptimaliseerd en werkt dan ook niet goed.

* Student laat zien hoe Progressive Enhancement toe te passen in Web Development
  * Er is nog heel veel ruimte voor progressive enhancements. Zoals eerder al aangegeven is er gewoon niet genoeg tijd geweest om elke pagina te voorzien van een serverside rendered versie, wat ik wel jammer vind. De core functionaliteiten werken hierdoor ook niet zonder javascript, wat ik wel een beetje zie als een gemiste kans. 

* Student laat zien hoe Feature Detection kan worden toegepast in Web Development
  * Hier is uiteindelijk geen aandacht meer naar uitgegaan, dit vooral omdat de opdrachtgever aangaf dat de gebruiker vooral op populaire browsers de applicatie zou bezoeken. Dit is wel jammer want de applicatie werkt hierdoor alleen maar goed op chrome. Ook werken sommige gebruikte input types helemaal niet op andere browsers waardoor het lijkt of de applicatie niet echt werkt. Helaas weer een gemiste kans.


## Web Design

* Student laat zien hoe de Exclusive Design Principles zijn toegepast in het ontwerp.
   * De web applicatie laat nog niet echt zien wat de meerwaarde voor de doelgroep is. Er is een boel informatie die uiteindelijk wel te vinden zou moeten zijn nog niet geïntegreerd. Ik zou zeggen dat wij dit dan ook niet hebben kunnen toepassen in onze case

* Er is een user scenario geschreven dat aansluit bij de identiteit van de test persoon.
   * Wij hebben geen user scenario geschreven omdat wij dit vergeten zijn. Wel hebben wij een aantal keren getest met klasgenoten, en familie. Wij hebben helaas maar 1 test kunnen doen met iemand uit onze doelgroep. Wij hebben uiteindelijk geen tijd meer gehad om alle verbeteringen uit de test te verwerken. Wel hebben wij ons best gedaan om uiteindelijk goed contact te houden met de opdrachtgever, en hun te vragen wat zij van het ontwerp vonden. Hier hebben wij snel op in proberen te spelen door hun feedback te verwerken.

## Real Time Web

Dit vak is helaas niet aan bode gekomen. Waar wij dit uiteindelijk nog wel voor zouden kunnen gebruiken is het versturen van chat berichten van music supervisors naar grote muziekoffices zoals Universal. Wij hebben ons project alleen afgebakend op het zoeken naar, en het vinden van informatie over nummers. Vandaar dat er verder nog geen zelfgeschreven realtime element in de applicatie zit.
