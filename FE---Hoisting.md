<img width="1200" alt="Schermafbeelding 2020-04-12 om 11 45 05" src="https://user-images.githubusercontent.com/59669604/79065769-13b76e00-7cb3-11ea-9fec-687910fe507b.png">

# Hoisting :sparkles: 

De browser pakt alle declarations van variabele. Dat betekent dat alle variabele declarations en named functions naar de top van de file gaan. Niet letterlijk, maar figuurlijk: op die manier leest javascript door je code heen. Daardoor kan het langer duren om de content daadwerkelijk te laten zien aan de gebruiker, wat ‘vertraging’ oplevert. Als je bv. een console.log() boven een variabele declaration zet, krijg je undefined, omdat de variabele declaration naar boven is gegaan, maar de value wel daaronder is gebleven, die hij dan niet kan vinden zegmaar.

Hoisting gebeurd automatisch en dat komt omdat JavaScript eigenlijk 2 keer door de code heengaat. Compile en run time. 

_Voorbeeld:_

``` javascript
Var a = “first”;
Var b = “second”;
Var c = “third”;
```

Dus hij pakt var a, b en c uit de code en voordat hij iets laat zien in de browser, stopt hij ze bovenin de website, on top of the file. Je kan de code dan altijd overal vanuit de code pakken.

_Als je bv dit doet:_

``` javascript
Var a = “first”;
Var b = “second”;
Var c = “third”;

Console.log(d);

Var d = ‘fourth’;
// undefined
```

Dan krijg je undefined, omdat hij var d niet kan vinden. Deze wordt aangemaakt, na de console.log(). dus wanneer de console.log(d) afgaat, kan hij var d nog niet zien. Daarom krijg je undefined.

_Indien je dit bv doet, doet hij het wel goed:_

``` javascript
Var a = “first”;
Var b = “second”;
Var c = “third”;
d = ‘fourth’;

Console.log(d);

Var d;
// fourth
```

Dit komt door hoisting. Je geeft een waarde aan var d mee, waardoor hij al voor de console.log weet wat er in var d zit, waardoor hij deze kan loggen met fourth.
 
## Named function en hoisting:

_Voorbeeld:_

``` javascript
Console.log(example());

Function example(){
	Var a = 10;
	Return a;
}
//10 (= een named function)
```

In dit geval kan het dus wel, dat hij 10 teruggeeft! Dit komt omdat hij de function uit de code haalt en het boven in de file/browser plaatst, zodat je het op elke plaats in de code kan gebruiken, omdat het gehoisted is.

### Nadelen hoisting (enkel als je echt heeeel veel code hebt, voor een hele grote website bv.):

* Als je teveel code hoist, kan het space opnemen van de browser (net zoals bij global scopes het geval is, daarbij kan je ook overal bij de code komen), voordat de gebruiker daadwerkelijk content in de browser ziet. Waardoor het iets langer kan duren voordat de gebruiker de content daadwerkelijk ziet. Om deze reden wil je niet (teveel) code hoisten als je een hele lange code hebt, tenzij je er een goede reden voor hebt. 

Probeer dus teveel te vermijden, tenzij je er een goede reden voor hebt om wel gebruik te maken van hoisten. Hoe vermijd je hoisting?

- Don’t declare variables outside of functions (global scopes), maar plaats ze binnen functies.

### Voordelen hoisting

* Je kan overal vanuit de code, de juiste variabele en functies gebruiken.

## Mijn jobstory

Hoisting is iets wat automatisch gaat en dat betekent dat je er rekening mee moet houden dat dit gebeurd in je code. Een voorbeeld van hoisting in mijn code, over wat er verkeerd kan gaan:

``` javascript
const myButton = document.getElementById("loveButton");
const myText = document.getElementById("clickText");

let clicked;

myButton.addEventListener("click", function handleClick() {
  clicked++;
  myText.innerText = `Je hebt ${clicked} keer op mij geklikt!`;
});

let clicked = 0;
// Uncaught SyntaxError: Identifier 'clicked' has already been declared
```
In dit voorbeeld maak ik eerst een global variabele aan, myButton. Dit is de button, waarop ik daaronder een addEventListener plaats. Onder de functie geef ik pas een waarde mee aan de clicked variabele. Hierdoor kon de functie die daarboven staat, deze variabele nog niet vinden (JavaScript leest van boven naar beneden, en wanneer een code gedeclareerd wordt, dus wanneer er een waarde in wordt gezet, dan vliegt hij figuurlijk naar boven). Hij was namelijk boven de functie wel gedefinieerd, maar niet gedeclareerd. Hierdoor ontstaat een error.

Hierdoor zou de code wel werken:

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

Deze code werkt, omdat hier de variabele gedeclareerd en gedefinieerd wordt binnen de functie, waar hij nodig is. Daardoor kan de functie de variabele vinden.

_Bronnen_
* Afbeelding: https://poetsandquants.com/2018/01/24/average-gmat-scores-at-the-pq-top-50/
* mmtuts. (2018). 18: Hoisting in JavaScript Explained | What is Hoisting in JavaScript | JavaScript Tutorial [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=ppMlvGMT2qE

