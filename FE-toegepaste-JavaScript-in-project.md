![maxwell-nelson-taiuG8CPKAQ-unsplash](https://user-images.githubusercontent.com/59669604/77156413-9deb2880-6a9f-11ea-97d2-852a69fe7a9c.jpg)

## Preview profile picture

<img width="200" alt="Schermafbeelding 2020-04-12 om 18 23 33" src="https://user-images.githubusercontent.com/59669604/79116170-08824200-7d88-11ea-86a3-54123746c111.png">

``` javascript
// bron: https://www.webtrickshome.com/faq/how-to-display-uploaded-image-in-html-using-javascript
const profilePic = document.getElementById("inputProfilePic");

if(profilePic){																					
	profilePic.addEventListener("change", function(event){ 
		const image = document.getElementById("output");   
		image.src = URL.createObjectURL(event.target.files[0]);
	})
}
```

### Uitleg code

Deze code zorgt ervoor dat wanneer een gebruiker een profielfoto upload, dat je dan gelijk een preview van de afbeelding ziet. De afbeelding komt in de image tag #output. Dit gebeurd enkel wanneer de id inputProfilePic op de html site te vinden is, anders niet.

## Click button

<img width="288" alt="Schermafbeelding 2020-04-12 om 17 24 45" src="https://user-images.githubusercontent.com/59669604/79116283-539c5500-7d88-11ea-976d-29dc0a64403a.png">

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

### Uitleg code

Deze event handler zorgt ervoor dat wanneer je op de button klikt #loveButton, dat je dan krijgt te zien hoevaak je op die button hebt geklikt. Dit komt door de clicked++, die er telkens 1 bij op telt, wanneer je klikt. Dit weergeeft hij in een <p> tag (#clickText). Dit gebeurd enkel wanneer de id loveButton op de html site te vinden is, anders niet.

## Alert box, voordat profiel wordt aangemaakt

<img width="450" alt="Schermafbeelding 2020-04-12 om 18 44 49" src="https://user-images.githubusercontent.com/59669604/79116385-a5dd7600-7d88-11ea-8799-479579cd7ca4.png">

``` javascript
const alertButton = document.getElementById("alertBox");

if (alertButton){																				// indien alertButton op die specifieke html page staat, voer dan de functie uit.
alertButton.addEventListener("click", function(){
	 alert("Weet u zeker dat u alles goed heeft ingevuld? Dan word je profiel nu aangemaakt!");
	})
}
```

### Uitleg code

Deze functie heb ik op de button van de een na laatste pagina geplaatst. Wanneer daarop geklikt wordt, krijg je deze alert te zien. Mocht je er toch niet zeker van zijn, dan kan je altijd nog met het pijltje terug naar de vorige pagina. Wel tevreden? Dan klik je op OK! Dit gebeurd enkel wanneer de id alertBox op de html site te vinden is, anders niet.

## Reset button in formulier

<img width="361" alt="Schermafbeelding 2020-04-12 om 18 38 26" src="https://user-images.githubusercontent.com/59669604/79116437-c4437180-7d88-11ea-823f-abe2f38d43e0.png">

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

### Uitleg code

Ik heb speciaal voor Frontend een reset button in het design gecreëerd. Wanneer je op die button klikt, gaat deze functie af, die het ingevulde formulier met 1 knop leegt. Dit gebeurd enkel wanneer de id resetButton is gevonden in de html, is deze gevonden? Dan voer hij een specifieke functie af, enkel wanneer het juiste id formulier gevonden is.

## Calculate the age

<img width="360" alt="Schermafbeelding 2020-04-12 om 18 21 41" src="https://user-images.githubusercontent.com/59669604/79116489-e89f4e00-7d88-11ea-80ac-cf45a46904d7.png">

``` javascript
// bron: https://stackoverflow.com/questions/21336881/how-to-get-the-age-from-input-type-date-using-html-js
const inputDate = document.getElementById("bday");

if (inputDate){																					
inputDate.addEventListener("change", function(){				
	 let stringDate = "Jouw verjaardag is op: ";
	 const bdateInput = inputDate.value;									
	 const bday = +new Date(bdateInput);
	 stringDate += bdateInput + ", jij bent " + ~~ ((Date.now() - bday) / (31557600000)) + "."; 
	 const theBday = document.getElementById("resultBday");
	 theBday.innerHTML = stringDate;											
	})
}
```

## Uitleg code

Doormiddel van 'inputDate.value', haal je de waarde die ingevuld is bij het input type date, eruit. Door middel van een rekensom die daaronder in de functie plaatsvindt, kan je de leeftijd uitrekenen van diegene en door middel van een innerHTML kan je dit weergeven aan de gebruiker. Deze functie wordt enkel uitgevoerd, wanneer de id bday is gevonden in een html bestand.

## Find the match

``` javascript



