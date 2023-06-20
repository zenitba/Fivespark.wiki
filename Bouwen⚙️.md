## PE
ik heb PE toegepast door 3 manieren:
1. Ik ben begonnen met het bouwen van een solide basis door gebruik te maken van goed gestructureerde en semantische HTML. De inhoud van de webpagina's is op een logische en betekenisvolle manier gemarkeerd, waarbij de juiste HTML-elementen worden gebruikt voor de betreffende inhoud.
2. Ik heb de website responsive gemaakt en mobile first begonnen en aangepast aan verschillende schermformaten en apparaten door gebruik te maken van CSS-mediaquery's. Hierdoor ziet de website er goed uit en is deze bruikbaar op zowel desktopcomputers als mobiele apparaten.
3. 
## Performance

### Lazy load

Ik heb Lazy loading toegepast op de afbeelding met de bron "afbeelding.jpg" door het attribuut "loading" toe te voegen met de waarde "lazy". Hierdoor wordt de afbeelding pas geladen wanneer deze zichtbaar wordt tijdens het scrollen op de pagina. Dit heeft geholpen om de laadtijd van de pagina te optimaliseren, aangezien afbeeldingen die niet direct zichtbaar zijn, pas worden geladen op het moment dat ze nodig zijn. Met deze implementatie is de initiële laadtijd van de pagina verkort en zijn de prestaties van de website verbeterd.

### Spinner Loader

Ik heb een spinner loader toegevoegd aan de website. Om de prestaties te verbeteren, heb ik eerst de gif geconverteerd naar webp. Het originele gif-bestand was namelijk te groot en niet optimaal voor de performance.


Ik heb een ID "preloader" toegevoegd aan de loader in de body.

Het JavaScript is gekoppeld aan de loader, waardoor er functionaliteit is toegevoegd die ervoor zorgt dat de loader niet meer zichtbaar is zodra de data volledig is ingeladen. Door deze koppeling kan het JavaScript de weergave van de loader beheren op basis van het laadproces van de website, waardoor een naadloze overgang mogelijk is van de laadstatus naar de daadwerkelijke inhoud van de webpagina.

### Responsive Image

Met behulp van het `<picture>`element, `srcset` en `sizes` attributen kun je ervoor zorgen dat de browser de geschikte afbeelding selecteert op basis van het beschikbare schermformaat en de grootte. Hierdoor wordt een optimale weergave en prestatie van de afbeeldingen bereikt op verschillende apparaten en schermformaten.

## Accesbility

Ik heb semantische EJS-elementen gebruikt, zoals `<header> `,`<nav>`, `<main>`, `<article>`,` <section>`, enz om de structuur en betekenis van mijn inhoud te verbeteren. Hierdoor wordt de website beter begrepen door screenreaders en andere hulptechnologieën, waardoor de toegankelijkheid voor gebruikers met verschillende beperkingen wordt vergroot.

Daarnaast heb ik beschrijvende alt-tekst toegevoegd aan mijn afbeeldingen, waardoor mensen met visuele beperkingen de inhoud van de afbeeldingen kunnen begrijpen via een schermlezer of alternatieve weergave.

Om ervoor te zorgen dat de website toegankelijk is op verschillende apparaten, heb ik ook gezorgd voor een responsive design. Dit betekent dat de website zich aanpast aan verschillende schermformaten en apparaten.

Bovendien heb ik rekening gehouden met kleurencontrasten door de kleuren te testen met behulp van een color contrast analyzer. Dit zorgt ervoor dat de tekst goed leesbaar is voor mensen met visuele beperkingen.


## Node

Ik ben als eerste begonnen met het installeren van de benodigde packages, en op basis daarvan heb ik een basis node-omgeving opgezet voor de API.

## API
Ik had wat moeite met de API 
## CSS Animations

Na de CSS-DAYS heb ik inspiratie opgedaan om te experimenteren met CSS-animaties. Ik gaf mezelf een uitdaging om kleine interacties te creëren zoals:
Sticky Nav
Hidden
Scale