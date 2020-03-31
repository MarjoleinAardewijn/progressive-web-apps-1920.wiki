> Je snapt het verschil tussen client side en server side renderen en kan server side rendering toepassen voor het tonen van data uit een API

Wanneer je server-side rendered dan bouw je de DOM al helemaal op de server op, dus al voordat het in de browser te zien is. Op deze manier is de DOM al helemaal compleet wanneer hij in de browser te zien is. In tegenstelling met client-side renderen waar je eerst de basis HTML rendered en daarna met behulp van JavaScript (JS) HTML voor andere dingen aan de DOM toevoegt.

In deze heb heb ik alle HTML server-side gerenderd en is client-side terug te vinden in de lazy loading die ik heb toegepast. Hier heb ik namelijk in de HTML een het attribuut `data-src` gezet en verander ik die met JS nadat de DOM al opgezet is naar `src` wanneer de afbeelding in de viewport komt. En pas ik dus client-side de DOM aan. Door de afbeeldingen te lazy loaden heb ik de website dus progressively enhanced.

> Je begrijpt hoe een Service Worker werkt en kan deze in jouw applicatie op een nuttige wijze implementeren.

Door gebruik te maken van een Service Worker (SW) werkt de app ook (gedeeltelijk) offline. Dit geeft een 'instant' gevoel aan de gebruiker. De app kan offline werken doordat ik wanneer de SW geïnstalleerd wordt de basis bestanden zoals de CSS, JS, home pagina en de offline pagina cache. Hierdoor is om gebruik te maken van deze bestanden geen internet meer nodig. Maar voor alle andere requests naar de server die gedaan worden is dat wel nog nodig. Om ervoor te zorgen dat wanneer er geen internet is de gebruiker geen lege pagina te zien krijgt, geeft ik de offline pagina terug wanneer er geen internet is. Op deze manier krijgt de gebruiker de feedback terug dat er geen internet is , wat wel nodig is om de gevraagde pagina te bekijken.

Om ervoor te zorgen dat zoveel mogelijk pagina's zonder internet te bekijken zijn, cache ik na elke request naar de server te pagina. Dit zorgt ervoor dat de gebruiker de volgende keer dat hij die pagina bezoekt geen internet meer nodig heeft en dus niet de offline pagina te zien krijgt.

De SW doet dit allemaal doordat hij tussen de server en de browser inzit en elke keer wanneer er een request gedaan wordt naar de server de SW eerst kijkt of dit mogelijk is en of hij nog dingen daartussen moet doen, zoals dingen aan de cache toevoegen. Doordat hij hiertussen zit, kan hij dus ook een request van een pagina die al gecached is opvangen en terugsturen aan de gebruiker uit de cache en hoeft er dus überhaupt geen request gedaan te worden naar de server. Dit kan uiteindelijk voor een gebruiker veel tijd schelen.

> Je begrijpt hoe de critical rendering path werkt, en hoe je deze kan optimaliseren

Het Critical Rendering Path is de reeks stappen die de browser doorloopt om de HTML, CSS en JavaScript om te zetten naar pixels op het scherm. Door de critical rendering path te optimaliseren, verbeter je de performance van de website. Dit houd, heel simpel gezegd, in dat de website hierdoor sneller laad en de gebruiker dus sneller iets op de website kan doen en zich minder snel zal ergeren. 

Om de Critical Rendering Path te optimaliseren heb ik verschillende optimalisaties gedaan. Hoe en wat ik precies heb gedaan is te zien in mijn README onder [Performance Enhancements](https://github.com/MarjoleinAardewijn/progressive-web-apps-1920#performance-enhancements). En wat dit precies voor invloed had uiteindelijk is te zien in de [conclusie](https://github.com/MarjoleinAardewijn/progressive-web-apps-1920#conclusion).
