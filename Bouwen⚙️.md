## Node
Als eerst ben ik begonnen met de basis zoals node installeren en de packages.

Daarnaast heb ik de mappenstructuur opgezet met daarin:
* Public folder voor assets, fonts, scripts & styles.

* Views folder voor alles wat te maken heeft met pages. Denk hierbij aan een modules folder, partials folder en een index.ejs file.

* .gitignore file om ervoor te zorgen dat de een aantal files en folders niet mee worden gestuurd met een commit, zoals de node_modules 
folder.


Daarna plaatste ik de initiële code in het bestand server.js. Dit omvat het importeren van de vereiste functies uit pakketten, het configureren van de server en het opzetten van een index-get.

```node
import express from "express"
import bodyParser from "body-parser"
import * as path from "path"
import * as dotenv from "dotenv"
import fetch from "node-fetch";
```
### .ENV

In dit geval zit er een ACCESS_TOKEN bij, hier moet zorgvuldig mee worden omgegaan. Hiervoor heb ik dotenv gebruikt.
In de .env staat wat de API nodig heeft om data te kunnen fetchen.

## API
Ik heb een landingpage gemaakt met bijbehorende informatie over de categorie en de servicecontracten die zij bieden voor hun klanten. In de servicecontracten kun je zien welke activiteiten daarbij horen en de prijzen per contract.

Deze informatie voor de servicecontracten heb ik opgehaald uit de API door middel van de servicecontracten. Ik heb een verzoek gedaan aan de API om informatie over servicecontracten op te halen en deze informatie opgeslagen in de variabele 'servicecontracten'.

Vervolgens heb ik de servicecontracten gefilterd om alleen de relevante contracten te selecteren en ze opgeslagen in de variabele 'selectedContracts'. Daarna heb ik de gegevens opgehaald over de activiteiten die aan de servicecontracten zijn gekoppeld en deze opgeslagen als 'contract_basic', 'contract_complete' en 'contract_premium'.

Op deze manier worden de servicecontracten en activiteiten dynamisch geladen en getoond aan de gebruiker wanneer ze de servicepagina bezoeken.


```node
 const serviceContracts = await dataFetch("https://api.fivespark.com/items/service_contracts")
  const selectedContracts = serviceContracts.data.filter(contract => contract.id === 3 || contract.id === 4 || contract.id === 7)


  const activitiesServicesContracts = await dataFetch("https://api.fivespark.com/items/activities_service_contracts")

  const contract_basic = activitiesServicesContracts.data.filter(contract => contract.service_contracts_id === 3)
  const contract_complete = activitiesServicesContracts.data.filter(contract => contract.service_contracts_id === 4)
  const contract_premium = activitiesServicesContracts.data.filter(contract => contract.service_contracts_id === 7)


  const activityTranslations = await dataFetch("https://api.fivespark.com/items/activities_translations")

  console.log(activityTranslations)
  

  res.render("index", { selectedContracts, contract_basic, contract_premium, contract_complete, activityTranslations,})
})
```
## PE
Ik heb PE toegepast door 3 manieren:

1.Ik ben begonnen met het bouwen van een solide basis door gebruik te maken van goed gestructureerde en semantische HTML. De inhoud van de webpagina's is op een logische en betekenisvolle manier gemarkeerd, waarbij de juiste HTML-elementen worden gebruikt voor de betreffende inhoud.

2. Ik heb de website responsive gemaakt en mobile first begonnen en aangepast aan verschillende schermformaten en apparaten door gebruik te maken van CSS-mediaquery's. Hierdoor ziet de website er goed uit en is deze bruikbaar op zowel desktopcomputers als mobiele apparaten.
```css
/* Media Query For Desktop */
@media only screen and (min-width: 1200px) {
/* Media Query For Tablet */
@media only screen and (min-width: 768px) {
/* Media Query For Mobile */
@media only screen and (min-width: 600px) {
```
3. js.enable & js.disable. 
```js
// loader
var loader = document.getElementById("preloader");

if (typeof window === 'undefined') {
  // JavaScript is disabled
  loader.classList.add("js-disable");
} else {
  // JavaScript is enabled
  loader.classList.add("js-enable");

  window.addEventListener("load", function(){
    loader.style.display = "none";
  });
}
```
Ik heb eerst het element met de id "preloader" opgehaald en toegewezen aan de variabele "loader". Vervolgens controleer ik of JavaScript is uitgeschakeld door te kijken of het object "window" gedefinieerd is.

Als JavaScript is uitgeschakeld, voeg ik de klasse "js-disable" toe aan het element. Dit stelt me in staat om de laadindicator op een alternatieve manier weer te geven die werkt zonder JavaScript.

Als JavaScript is ingeschakeld, voeg ik de klasse "js-enable" toe aan het element. Dit geeft me de mogelijkheid om de laadindicator op een andere manier weer te geven die specifiek is voor wanneer JavaScript beschikbaar is.

Daarnaast voeg ik een gebeurtenisluisteraar toe voor het "load"-evenement van de pagina. Wanneer de pagina volledig is geladen, verberg ik de laadindicator door de "display"-eigenschap van het element in te stellen op "none". Dit zorgt ervoor dat de laadindicator niet meer zichtbaar is nadat de pagina is geladen.

## Performance

### Lazy load

Ik heb Lazy loading toegepast op de afbeelding door het een attribuut "loading" toe te voegen met de waarde "lazy". Hierdoor wordt de afbeelding pas geladen wanneer deze zichtbaar wordt tijdens het scrollen op de pagina. Dit heeft geholpen om de laadtijd van de pagina te optimaliseren, aangezien afbeeldingen die niet direct zichtbaar zijn, pas worden geladen op het moment dat ze nodig zijn. Met deze implementatie is de initiële laadtijd van de pagina verkort en zijn de prestaties van de website verbeterd.
```ejs
<img src="style/img/2.png" class="project-img" loading="lazy" alt="image 5 sparks" width="50px" height="30px">
```
### Spinner Loader

Ik heb een spinner loader toegevoegd aan de website. Om de prestaties te verbeteren, heb ik eerst de gif geconverteerd naar webp. Het originele gif-bestand was namelijk te groot en niet optimaal voor de performance.

### Responsive Image

Met behulp van het `<picture>`element, `srcset` en `sizes` attributen kun je ervoor zorgen dat de browser de geschikte afbeelding selecteert op basis van het beschikbare schermformaat en de grootte. Hierdoor wordt een optimale weergave en prestatie van de afbeeldingen bereikt op verschillende apparaten en schermformaten.
```ejs
<picture>
<source srcset="style/img/2.png" type="image/webp">
<img src="style/img/2.png" class="project-img" loading="lazy" alt="image 5 sparks" width="50px" height="30px">
</picture>
```
### @font-face
Het gebruik van de font-display: swap; eigenschap is performance-vriendelijk. Deze eigenschap zorgt ervoor dat de tekst direct wordt weergegeven met een fallback-lettertype terwijl het aangepaste lettertype nog aan het laden is. Zodra het aangepaste lettertype is geladen, wordt het toegepast op de tekst, wat zorgt voor een betere gebruikerservaring.
```css
@font-face {
  font-family: 'T-Star Pro', sans-serif;
  font-style: normal;
  src: url('https://fonts.cdnfonts.com/css/t-star-pro');
  font-display: swap;
}
```


## Accesbility

Ik heb semantische html-elementen gebruikt, zoals `<header> `,`<nav>`, `<main>`, `<article>`,` <section>`, enz om de structuur en betekenis van mijn inhoud te verbeteren. Hierdoor wordt de website beter begrepen door screenreaders en andere hulptechnologieën, waardoor de toegankelijkheid voor gebruikers met verschillende beperkingen wordt vergroot.

Daarnaast heb ik beschrijvende alt-tekst toegevoegd aan mijn afbeeldingen, waardoor mensen met visuele beperkingen de inhoud van de afbeeldingen kunnen begrijpen via een schermlezer of alternatieve weergave.
```ejs
alt="logo fivespark"
```
Om ervoor te zorgen dat de website toegankelijk is op verschillende apparaten, heb ik ook gezorgd voor een responsive design. Dit betekent dat de website zich aanpast aan verschillende schermformaten en apparaten.

```css
/* Media Query For Desktop */
@media only screen and (min-width: 1200px) {
/* Media Query For Tablet */
@media only screen and (min-width: 768px) {
/* Media Query For Mobile */
@media only screen and (min-width: 600px) {
```
Bovendien heb ik rekening gehouden met kleurencontrasten door de kleuren te testen met behulp van een color contrast analyzer. Dit zorgt ervoor dat de tekst goed leesbaar is voor mensen met visuele beperkingen.

## CSS Animations

Na de CSS-DAYS heb ik inspiratie opgedaan om te experimenteren met CSS-animaties. Ik gaf mezelf een uitdaging om kleine interacties te creëren zoals:

**Sticky Nav:**
```css
#header {
	position: fixed;
	z-index: 1000;
	left: 0;
	top: 0;
	width: 100vw;
	height: auto;
}
#header .header {
	min-height: 1vh;
	background-color: rgba(31, 30, 30, 0.63);
  transition: 0.3s ease background-color;
}
```

**Hidden:**

>bron: https://www.youtube.com/watch?v=T33NN_pPeNI

```css
.hidden{
  opacity:0;
  transition: 0.5s;
  transform: scale(0)
}

.show{
  opacity: 1;
  transform: translateY(-20px);
  transform: scale(1);
}
.hidden .js-disable{
  display: block;
}
```
```js
const observer = new IntersectionObserver((entries) => {
  entries.forEach((entry) =>{
    console.log(entry)
    if (entry.isIntersecting){
      entry.target.classList.add('show');
    } else {
      entry.target.classList.remove('show');
    } 
  });
});

const hiddenElements = document.querySelectorAll('.hidden');
hiddenElements.forEach((el) => observer.observe(el));
```
**Text reveal name:**

```css
#hero h1:nth-child(1) {
	animation-delay: 1s;
}
#hero h1:nth-child(2) {
	animation-delay: 2s;
}
#hero h1:nth-child(3) {
	animation: text_reveal_name 0.5s ease forwards;
	animation-delay: 3s;
}
```
**Scale:**

:hover element gegevens en met scale wordt de class vergroot.
```css
transform: scale(1.1);
```