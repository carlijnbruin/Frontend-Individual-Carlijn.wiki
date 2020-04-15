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

Deze code zorgt ervoor dat wanneer een gebruiker een profielfoto upload, ze gelijk een preview van de afbeelding zien. De afbeelding komt in de `const image = document.getElementById("output");` te staan. Dit gebeurd enkel wanneer de `const profilePic = document.getElementById("inputProfilePic");` op de html site te vinden is, anders niet.

## Click button

<img width="288" alt="Schermafbeelding 2020-04-12 om 17 24 45" src="https://user-images.githubusercontent.com/59669604/79116283-539c5500-7d88-11ea-976d-29dc0a64403a.png">

``` javascript
const myButton = document.getElementById("loveButton");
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

Deze event handler zorgt ervoor dat wanneer je op de button klikt `const myButton = document.getElementById("loveButton");` button klikt, dat je dan krijgt te zien hoevaak je op die button hebt geklikt. Dit komt door de `clicked++`, die er telkens 1 bij op telt, wanneer je op de button klikt. Dit weergeeft hij in een <p> tag `const myText = document.getElementById("clickText");`, door middel van `myText.innerText = ""`. Dit gebeurd enkel wanneer de `const myButton = document.getElementById("loveButton");` op de html site te vinden is, anders niet.

## Alert box, voordat een profiel daadwerkelijk wordt aangemaakt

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

Deze functie heb ik op de button van de een na laatste HTML pagina geplaatst. Wanneer er op de `const alertButton = document.getElementById("alertBox");` button geklikt wordt, krijg je een alert te zien. Mocht je er toch niet zeker van zijn dat je een profiel aan wil maken, dan kan je altijd nog met het pijltje terug naar de vorige pagina. Wel tevreden? Dan klik je op OK! Dit gebeurd enkel wanneer de `const alertButton = document.getElementById("alertBox");` op de html site te vinden is, anders niet.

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

Ik heb speciaal voor Frontend een reset button in het design gecreëerd. Wanneer je op de `const resetButton = document.getElementById("resetButton");` button klikt, wordt de functie uitgevoerd, die het ingevulde formulier met 1 knop leeg haalt. Dit gebeurd enkel wanneer de `const resetButton = document.getElementById("resetButton");` button is gevonden in de HTML pagina. Indien deze gevonden is, dan voer hij de functie af, anders niet.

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

Doormiddel van `const bdateInput = inputDate.value`, haal je de waarde die ingevuld is bij het `input type="date"`, eruit. Door middel van een rekensom die daaronder in de functie plaatsvindt, kan je de leeftijd uitrekenen van de gebruiker en door middel van `theBday.innerHTML = stringDate;` kan je dit weergeven aan de gebruiker. Deze functie wordt enkel uitgevoerd, wanneer de `const inputDate = document.getElementById("bday");` is gevonden in een HTML bestand.

## Find the match //in extra file

``` javascript
class Single{                                                
  constructor(firstname, age, gender, smoking){              
    this.firstName = firstname;                              
    this.age = age;                                           
    this.gender = gender;
    this.smoking = smoking;
  }

  olderThan30(){                                            
    if (this.age > 30){                                     
      return true;                                          
    }
      return false;
  }

  isMan(){
    if (this.gender == 'man'){
      return true;
    }
      return false;
  }

  isSmoking(){
    if (this.smoking == 'wel'){
      return true;
    }
      return false;
  }
}


function showPicture(olderThan30, isMan, isSmoking){
  const img = document.querySelector("img");                   
  if (olderThan30 && isMan && isSmoking == false){              
    img.src = 'images/old-woman.jpg';
    //laat deze foto zien van oude vrouw
  } else if (olderThan30 == false && isMan && isSmoking == false){
    img.src = 'images/young-woman.jpg';
    //laat foto zien van jonge vrouw
  } else if (olderThan30 && isMan == false && isSmoking == false){
    img.src = 'images/old-man.jpg';
    //laat foto zien van van oude man
  } else if (olderThan30 == false && isMan && isSmoking){
    img.src = 'images/young-woman-smoking.jpg';
  } else if (olderThan30 && isMan == false && isSmoking){
    img.src = 'images/old-man-smoking.jpg';
  } else if (olderThan30 && isMan && isSmoking){
    img.src = 'images/old-woman-smoking.jpg';
  } else if (olderThan30 == false && isMan == false && isSmoking){
    img.src = 'images/young-man-smoking.jpg';
  } else {
    img.src = 'images/young-man.jpg';
    //laat foto zien van jonge man
  }
}


const btn = document.querySelector('button');                   

btn.addEventListener('click', function(){
  const smoking = document.getElementById('smoking').value      
  const firstName = document.getElementById('firstname').value; 
  const age = document.getElementById('age').value;             
  const gender = document.getElementById('gender').value;      
  single1 = new Single(firstName, age, gender, smoking);       
  showPicture(single1.olderThan30(), single1.isMan(), single1.isSmoking()); 
  console.log(single1.firstName);
})
```

In bovenstaand voorbeeld heb ik een Class met een constructor gebouwd, en daarin gebruik ik de 'this' method. De this method verwijst naar het object die je aanmaakt bij de constructor. Daarna zet ik functies in die Class, om later naar te refereren, hierin staan bepaalde voorwaarden over de 'this' methods. Als je dan (beneden in de code) op de button klikt, dan gaat er een anonieme functie af: `btn.addEventListener('click', function(){..}`, waarin een nieuw object van de constructor van de class Single wordt gemaakt, met daarin de parameters die in ik boven in dit script heb aangemaakt: `single1 = new Single(firstName, age, gender, smoking);`. De ingevulde gegevens worden opgeslagen in variabele single1 (door de .value die achter de `document.getElementById('gender')` staat) en de `function showPicture(olderThan30, isMan, isSmoking){..}` wordt afgevuurd. In de parameters van `function showPicture()` worden de waardes geplaatst die in de drie functies daarboven zijn beschreven, dus dat zou dan true of false zijn. Hierdoor kan je conditions creëren, waardoor je de juiste informatie, op basis van de ingevulde gegevens van de gebruiker, kan laten zien. Dit wordt geplaatst in de `const img = document.querySelector("img");`  waar je een pad naar de image aan meegeeft, bijvoorbeeld: `img.src = 'images/old-woman.jpg';`.

Dit is een manier om context te gebruiken, en hier kan je ook zien waarom het gebruikt wordt.

<img width="1280" alt="Schermafbeelding 2020-04-13 om 19 21 05" src="https://user-images.githubusercontent.com/59669604/79169348-811aea00-7dec-11ea-8c62-270368571fbd.png">

<img width="1280" alt="Schermafbeelding 2020-04-13 om 19 21 26" src="https://user-images.githubusercontent.com/59669604/79169352-8415da80-7dec-11ea-8cea-d98c89c9dba4.png">

<img width="1280" alt="Schermafbeelding 2020-04-13 om 19 21 33" src="https://user-images.githubusercontent.com/59669604/79169355-85df9e00-7dec-11ea-957e-3a9783dcb4ba.png">
