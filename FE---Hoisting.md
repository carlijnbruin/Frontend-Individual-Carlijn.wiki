<img width="1200" alt="Schermafbeelding 2020-04-12 om 11 45 05" src="https://user-images.githubusercontent.com/59669604/79065769-13b76e00-7cb3-11ea-9fec-687910fe507b.png">

# Hoisting :sparkles: 

De browser pakt alle declarations van variabele. Dat betekent dat alle variabele declarations en named functions naar de top van de file gaan. Niet letterlijk, maar figuurlijk. Op die manier leest javascript door je code heen. Daardoor kan het langer duren om de content daadwerkelijk te laten zien aan de gebruiker, wat ‘vertraging’ oplevert. Stel dat je een `console.log()` boven een variabele declaration zet, dan krijg je undefined, omdat de variabele declaration naar de top van de file is gegaan, maar de value wel daaronder is gebleven, die de `console.log()` dan niet kan vinden.

Hoisting gebeurd automatisch en dat komt omdat JavaScript eigenlijk 2 keer door de code heengaat. Compile en run time. 

_Voorbeeld:_

``` javascript
Var a = “first”;
Var b = “second”;
Var c = “third”;
```

Hij pakt dus 'var a, b en c' uit de code en voordat hij iets laat zien in de browser, stopt hij ze bovenin de website: on top of the file. Je kan de code dan altijd overal vanuit de code gebruiken.

_Stel dat je onderstaande code uitvoert:_

``` javascript
Var a = “first”;
Var b = “second”;
Var c = “third”;

Console.log(d);

Var d = ‘fourth’;
// undefined
```

Dan is de uitkomst `undefined`, omdat de `console.log()` `Var d = ‘fourth’;` niet kan vinden. De reden hiervoor is dat deze aangemaakt wordt na de `console.log()`. Dus wanneer de `console.log(d)` afgaat, kan hij `Var d = ‘fourth’;` nog niet zien. Daarom krijg je undefined.

_Stel dat je de volgende code uitvoert, dan doet hij het wel:_

``` javascript
Var a = “first”;
Var b = “second”;
Var c = “third”;
d = ‘fourth’;

Console.log(d);

Var d;
// fourth
```

Dit komt door **hoisting**. Je geeft een value aan 'var d' mee, waardoor de `console.log()` van te voren al weet wat er in 'var d' zit, waardoor hij deze kan loggen met 'fourth'.
 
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

In dit geval kan het wel, dat hij 10 logt. Dit komt omdat `console.log()` de function uit de code haalt en het figuurlijk boven in de file/browser plaatst, zodat je de function op elke plaats in de code kan gebruiken, omdat het gehoisted is.

### Nadelen hoisting

Er komen vooral nadelen bij kijken als je echt heel veel code hebt, voor een hele grote website bijvoorbeeld.

* Als je teveel code hoist, kan het ruimte opnemen van de browser (net zoals bij global scopes het geval is, daarbij kan je ook overal vanuit de code, code van de global scope gebruiken), voordat de gebruiker daadwerkelijk content in de browser ziet. Hierdoor kan het iets langer duren voordat de gebruiker de content daadwerkelijk ziet. Om deze reden wil je niet (teveel) code hoisten (indien je een hele lange code hebt), tenzij je er een goede reden voor hebt. 

Probeer dus teveel hoisten te vermijden, tenzij je er een goede reden voor hebt om wel gebruik te maken van hoisten. Hoe vermijd je hoisting?

- Declareer variabele niet buiten functies (global scopes), maar plaats ze binnen functies.

### Voordelen hoisting

* Je kan overal vanuit de code, de juiste variabele en functies gebruiken (zoals bij global scopes).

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
In dit voorbeeld maak ik eerst een global variabele aan, `const myButton = document.getElementById("loveButton");`. Dit is de button, waarop ik daaronder een `.addEventListener` plaats. Onder de functie geef ik pas een waarde mee aan de `let clicked;` variabele. Hierdoor kan de functie die daarboven staat, deze variabele nog niet vinden (JavaScript leest van boven naar beneden en wanneer een code gedeclareerd wordt, dus wanneer er een waarde in wordt geplaatst, dan vliegt hij figuurlijk naar boven). Hij was namelijk boven de functie wel gedefinieerd, maar niet gedeclareerd. Hierdoor ontstaat een error.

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

Deze code werkt wel, omdat hier de variabele gedeclareerd en gedefinieerd wordt binnen de functie, waar hij nodig is. Daardoor kan de functie de variabele vinden.

_Bronnen_
* Afbeelding: https://poetsandquants.com/2018/01/24/average-gmat-scores-at-the-pq-top-50/
* mmtuts. (2018). 18: Hoisting in JavaScript Explained | What is Hoisting in JavaScript | JavaScript Tutorial [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=ppMlvGMT2qE

