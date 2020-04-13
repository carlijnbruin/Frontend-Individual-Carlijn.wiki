![maxwell-nelson-taiuG8CPKAQ-unsplash](https://user-images.githubusercontent.com/59669604/77156413-9deb2880-6a9f-11ea-97d2-852a69fe7a9c.jpg)

# Toegepaste JavaScript in mijn webapp

## Preview profile picture

<img width="355" alt="Schermafbeelding 2020-04-12 om 18 23 33" src="https://user-images.githubusercontent.com/59669604/79116170-08824200-7d88-11ea-86a3-54123746c111.png">

``` javascript
// bron: https://www.webtrickshome.com/faq/how-to-display-uploaded-image-in-html-using-javascript
var loadFile = function(event) {                          
	var image = document.getElementById('output');          
	image.src = URL.createObjectURL(event.target.files[0]);
};
```

### Uitleg code

Deze code zorgt ervoor dat wanneer een gebruiker een profielfoto upload, dat je dan gelijk een preview van de afbeelding ziet. De afbeelding komt in de image tag #output.

## Click button

<img width="288" alt="Schermafbeelding 2020-04-12 om 17 24 45" src="https://user-images.githubusercontent.com/59669604/79116283-539c5500-7d88-11ea-976d-29dc0a64403a.png">

``` javascript
console.log('Test, JavaScript werkt!');

const myButton = document.getElementById("loveButton");
const myText = document.getElementById("clickText");

let clicked = 0;

if(myButton){
        myButton.addEventListener('click', function handleClick() {
		clicked++;
		myText.innerText = `Je hebt ${clicked} keer op mij geklikt!`;
	});
}
```

### Uitleg code

Deze event handler zorgt ervoor dat wanneer je op de button klikt #loveButton, dat je dan krijgt te zien hoevaak je op die button hebt geklikt. Dit komt door de clicked++, die er telkens 1 bij op telt, wanneer je klikt. Dit weergeeft hij in een <p> tag (#clickText).

## Alert box, voordat profiel wordt aangemaakt

<img width="450" alt="Schermafbeelding 2020-04-12 om 18 44 49" src="https://user-images.githubusercontent.com/59669604/79116385-a5dd7600-7d88-11ea-8799-479579cd7ca4.png">

``` javascript
function alertBox(){
  alert('Weet u zeker dat u alles goed heeft ingevuld? Dan word je profiel nu aangemaakt!')
}
```

### Uitleg code

Deze functie heb ik op de button van de een na laatste pagina geplaatst. Wanneer daarop geklikt wordt, krijg je deze alert te zien. Mocht je er toch niet zeker van zijn, dan kan je altijd nog met het pijltje terug naar de vorige pagina. Wel tevreden? Dan klik je op OK!

## Reset button in formulier

<img width="361" alt="Schermafbeelding 2020-04-12 om 18 38 26" src="https://user-images.githubusercontent.com/59669604/79116437-c4437180-7d88-11ea-823f-abe2f38d43e0.png">

``` javascript
function resetForm(id_resetForm){
  document.getElementById(id_resetForm).reset();
}
```

### Uitleg code

Deze functie heb ik op de button gezet die bij het formulier hoort. Ik heb speciaal een reset button in het design gecreëerd. Wanneer je op die button klikt, gaat deze functie af, die het ingevulde formulier met 1 knop leegt.

## Calculate the age

<img width="360" alt="Schermafbeelding 2020-04-12 om 18 21 41" src="https://user-images.githubusercontent.com/59669604/79116489-e89f4e00-7d88-11ea-80ac-cf45a46904d7.png">

``` javascript
// bron: https://stackoverflow.com/questions/21336881/how-to-get-the-age-from-input-type-date-using-html-js
function submitBday(){
  let stringDate = "Jouw verjaardag is op: ";
  const bdateInput = document.getElementById('bday').value;
  const bday = +new Date(bdateInput);
  stringDate += bdateInput + ", jij bent " + ~~ ((Date.now() - bday) / (31557600000)) + ".";
  const theBday = document.getElementById('resultBday');
  theBday.innerHTML = stringDate;
}
```

## Uitleg code

Doormiddel van 'document.getElementById('bday').value', haal je de waarde die ingevuld is bij het input type date, eruit. Door middel van een rekensom die hierboven in de functie plaatsvindt, kan je de leeftijd uitrekenen van diegene en door middel van een innerHTML kan je dit weergeven aan de gebruiker.


