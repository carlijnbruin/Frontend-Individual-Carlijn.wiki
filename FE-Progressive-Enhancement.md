<img width="1000" alt="Schermafbeelding 2020-04-12 om 19 20 00" src="https://user-images.githubusercontent.com/59669604/79075383-cf4bc280-7cf2-11ea-989d-b97c331d5add.png">

# Progressive Enhancement

## Wat is progressive Enhancement?

In de loop der jaren zijn er ontzettend veel technische ontwikkelingen gebeurd, wat nog altijd zo door blijft gaan. Er zijn natuurlijk hele nieuwe devices, maar er zijn ook nog hele oude devices die gebruikt worden. Het liefst maak je softwares/apps voor de aller nieuwste devices, zodat je allerlei fancy dingen kan laten zien, maar dat betekent dat je een hele grote groep met oudere devices buitensluit. Voor hun moet het ook bruikbaar kunnen zijn en dus onderhouden worden. Om deze reden is het belangrijk om bij het coderen rekening te houden met oudere devices en om dus Progressive Enhanced te werken. Je moet er voor zorgen dat de webapp het ook doet zonder JavaScript en CSS, maar enkel met HTML of enkel met HTML en CSS. Hier zijn verschillende manieren voor. Het belangrijkste is dat de gebruiker de webapp kan blijven gebruiken, ondanks dat deze er qua styling niet mooi uit ziet.

## Jobstory
Wanneer ik opzoek ga naar een date, wil ik mij kunnen registreren op een datingssite en een profiel aanmaken, zodat ik in in contact kan komen met andere singles en zij met mij.

## Wat heb ik hieraan gedaan?

**HTML is voor de structuur:**
Gebruiker kan zich stap voor stap registreren en een profiel aanmaken, waarbij de data van de gebruiker in de database wordt geplaats. Ook kan de gebruiker de data bewerken.

**CSS is voor de lay-out:** 
Gebruiker kan zich door de toegankelijke lay out registreren en maakt daarmee een profiel aan.

**JavaScript is voor het gedrag (en fancy stuff):**
Gebruiker kan zich door de toegangelijke lay out registreren, daarmee een profiel aanmaken en deze bewerken. Door middel van JavaScript krijg de gebruiker wat extra informatie, wat fancy stuff.

## Wat gebeurd er als er geen JavaScript toegepast wordt?

De JavaScript die ik heb gebruikt is letterlijk voor de fancy stuff. 

### Uitrekenen van de leeftijd

Bij de input type date wordt er uitgerekend, wanneer de gebruiker bezig is met het invullen van de input type, hoe oud de gebruiker is en geeft dit weer. Dit is geen gemis als het er niet is, dan ziet de gebruiker gewoon de ingevulde datum.

Frontend JavaScript
``` javascript
// bron: https://stackoverflow.com/questions/21336881/how-to-get-the-age-from-input-type-date-using-html-js
const inputDate = document.getElementById("bday");

if (inputDate){																					// indien inputDate op die specifieke html page staat, voer dan de functie uit.
inputDate.addEventListener("change", function(){				// wanneer een pagina laadt, heet het een event. Event 'change' wordt uitgevoerd in het geval dat de user iets veranderd in de input type.
	 let stringDate = "Jouw verjaardag is op: ";
	 const bdateInput = inputDate.value;									// haalt de waarde die is ingevuld uit de input type date
	 const bday = +new Date(bdateInput);
	 stringDate += bdateInput + ", jij bent " + ~~ ((Date.now() - bday) / (31557600000)) + "."; // Hier wordt de leeftijd uitgerekend
	 const theBday = document.getElementById("resultBday");
	 theBday.innerHTML = stringDate;											// hier komt het allemaal in theBday (p) te staan in de HTML.
	})
}
```

<img width="360" alt="Schermafbeelding 2020-04-12 om 18 21 41" src="https://user-images.githubusercontent.com/59669604/79074055-7b3ce000-7cea-11ea-8b3f-6ae4e5ef0dad.png">

### Preview van de geuploade profielfoto

Wanneer de gebruiker een profielfoto uploadt, ziet de gebruiker direct een preview van de geuploade foto. Dit vind ik zelf toch wel belangrijk bij mijn jobstory. Voor gebruikers is dit hele prettige feedback. Indien er geen Frontend JavaScript is, kan dit opgelost worden door backend, die ook een preview kan geven van een afbeelding. Stel dat je dat ook weg laat, dan is het jammer, maar kan de foto alsnog geupload worden. De afbeelding wordt wel opgeslagen in de database, via Mongodb via Backend Node.js en je wanneer je je profiel te zien krijgt, zie je wel je ingevulde profielfoto terug.

**Met frontend JavaScript**

``` javascript
// bron: https://www.webtrickshome.com/faq/how-to-display-uploaded-image-in-html-using-javascript
const profilePic = document.getElementById("inputProfilePic");

if(profilePic){																					// indien profilePic op die specifieke html page staat, voer dan de functie uit.
	profilePic.addEventListener("change", function(event){ // wanneer een pagina laadt, heet het een event. Event 'change' wordt uitgevoerd in het geval dat de user iets veranderd in de input type.
		const image = document.getElementById("output");    // de img tag waar de geuploade afbeelding in gepreviewd wordt.
		image.src = URL.createObjectURL(event.target.files[0]);
	})
}
``` 

Links met JavaScript, rechts zonder JavaScript:

<img width="200" alt="Schermafbeelding 2020-04-12 om 18 23 33" src="https://user-images.githubusercontent.com/59669604/79074100-bc34f480-7cea-11ea-8ccd-6ddced5a01bd.png"><img width="300" alt="Schermafbeelding 2020-04-12 om 18 34 01" src="https://user-images.githubusercontent.com/59669604/79074359-344fea00-7cec-11ea-8bff-75d59ca44dc6.png">

### Het deleten van een formulier

Ik heb ervoor gezorgd dat je met JavaScript een ingevuld formulier met 1 knop leeg kan maken. Dit kan je eventueel ook met HTML doen, maar ik vond dit meer bij 'gedrag' passen, in plaats van 'structuur' waar HTML voor dient. En je kan het ook zonder reset button doen, dat zie je heel veel bij formulieren.

``` javascript
const resetButton = document.getElementById("resetButton");

if (resetButton){
	const myFormIndex = document.getElementById("signUpForm");
	const myFormText = document.getElementById("addTextForm");																			// indien resetButton op die specifieke html page staat, voer dan de functie uit.
	if (myFormIndex){
		resetButton.addEventListener("click", function(){
			myFormIndex.reset();
		})
	} else if (myFormText) {
		resetButton.addEventListener("click", function(){
			myFormText.reset();
		})
	}
}
```

<img width="361" alt="Schermafbeelding 2020-04-12 om 18 38 26" src="https://user-images.githubusercontent.com/59669604/79074468-e2f42a80-7cec-11ea-8e2d-648c5de3d179.png">

### Click button die een getal countered

Dit is enkel een fancy element, maar heeft verder geen nut voor het registreren.

Frontend JavaScript
``` javascript
const myButton = document.getElementById("loveButton");	// global variable

if(myButton){ 																					// alleen uitvoeren als myButton aanwezig is
	const myText = document.getElementById("clickText");
	let clicked = 0;
	myButton.addEventListener('click', function handleClick() {
		clicked++;
		myText.innerText = `Je hebt ${clicked} keer op mij geklikt!`;
	})
}
```

<img width="288" alt="Schermafbeelding 2020-04-12 om 17 24 45" src="https://user-images.githubusercontent.com/59669604/79074571-79285080-7ced-11ea-8295-806dc245df3f.png">

### Alert box

Dit is ook enkel een fancy element, maar is niet perse nodig bij het registreren.

``` javascript
const alertButton = document.getElementById("alertBox");

if (alertButton){																				// indien alertButton op die specifieke html page staat, voer dan de functie uit.
alertButton.addEventListener("click", function(){
	 alert("Weet u zeker dat u alles goed heeft ingevuld? Dan word je profiel nu aangemaakt!");
	})
}
```

<img width="450" alt="Schermafbeelding 2020-04-12 om 18 44 49" src="https://user-images.githubusercontent.com/59669604/79074615-b7257480-7ced-11ea-9297-60a387b65713.png">

**Zonder JavaScript werkt de pagina dus prima! Veel wordt geregeld via backend (zoals data versturen en ophalen).**

## Wat gebeurd er als er geen JavaScript en CSS toegepast wordt?

Dan werkt de pagina nog prima, alleen ziet de pagina er qua uiterlijk niet mooi uit en je krijgt wat minder feedback, waardoor het minder prettig werkt voor gebruikers.

Bijvoorbeeld deze image in het input field, die aangeeft dat je het vak goed hebt ingevuld. Zo niet, dan wordt de border om de input type rood.

<img width="372" alt="Schermafbeelding 2020-04-12 om 18 33 21" src="https://user-images.githubusercontent.com/59669604/79074784-9873ad80-7cee-11ea-9ea0-50cf516aeb30.png">

Daarnaast kan je het nog wel persoonlijk maken voor de gebruiker, door middel van backend, door bijvoorbeeld de ingevulde username mee te nemen en te renderen om de voornaam pagina.

<img width="369" alt="Schermafbeelding 2020-04-12 om 18 33 41" src="https://user-images.githubusercontent.com/59669604/79074769-842fb080-7cee-11ea-9045-a9101c9fe1ce.png">

## Zonder JavaScript en CSS ziet het er zo uit, en werkt het nog volledig!:

Daarnaast wordt de validatie gedaan door HTML door middel van de 'required' code te plaatsen in de input types. Hierdoor moet de gebruiker iets invullen en kan je ook nog instellen waar het minimaal aan moet voldoen. Indien de gebruiker dat niet doet, dan komt er te staan dat je nog iets in moet vullen! Anders kan je niet verder.

<img width="637" alt="Schermafbeelding 2020-04-12 om 19 30 36" src="https://user-images.githubusercontent.com/59669604/79075590-1edebe00-7cf4-11ea-80eb-7dd17e238320.png">

<img width="780" alt="Schermafbeelding 2020-04-12 om 19 30 02" src="https://user-images.githubusercontent.com/59669604/79075593-23a37200-7cf4-11ea-9a35-8f45736a5a12.png">

_bronnen:_

* Afbeelding: https://medium.com/@lunamayjohansson/3-layers-of-progressive-enhancement-84ec77424694
* Ontwikkelen met progressive enhancement · Fronteers. (z.d.). Geraadpleegd op 5 april 2020, van https://fronteers.nl/blog/2015/05/ontwikkelen-met-progressive-enhancement





