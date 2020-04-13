<img width="800" alt="Schermafbeelding 2020-04-12 om 11 39 21" src="https://user-images.githubusercontent.com/59669604/79065646-562c7b00-7cb2-11ea-8f9f-edd8cbb8e64c.png">

# Closures :sparkles: 

De combinatie van een samen gebundelde functie, met referenties naar de surrounding state. Het geeft je toegang tot een outer function’s scope van een inner functie. Dus het gebruik van variabele die buiten de functie staan, in een functie. (= Dus een variabele die buiten een functie staat, is beschikbaar binnen een functie.)

**Voorbeeld:**

``` javascript
Const myName = “Carlijn”

Function printName() {
        Console.log(myName)
}

printName()
```

Elke scope heeft toegang tot alles buiten die scope.


**Een ander voorbeeld:**

``` javascript
let myName = “Carlijn” //let kan je de waarde later van veranderen

Function printName() {
	Console.log(myName)
}

myName = “Arnold”

printName()

// Arnold
```

**Hij pakt dus de meest recente value.**

**Nog een voorbeeld:**

``` javascript
let myName = “Carlijn” //bij let kan je de waarde later van veranderen

Function printName() {
	Console.log(myName)
}

myName = “Arnold”

printName()

myName = “Heleen”

printName()

// Arnold Heleen
```

Dit is een manier hoe je closures kan gebruiken, maar is niet de meest useful manier. De meest useful manier van closures is **een functie in een functie**.

**Voorbeeld:**

``` javascript
Function outerFunction(outerVariable) {
	Const outer2 = ‘Hi’
	Return function innerFunction(innerVariable) {
		Console.log(‘Outer Variable: ‘ + outerVariable)
		Console.log(‘Inner Variable: ‘ + innerVariable)
		Console.log(outer2)
	}
}

Const newFunction = outerFunction(‘outside’)

newFunction(‘inside’)

// Outer Variable: outside
// Inner Variable: inside
// Hi
```

De innerFunction houdt telkens de outerFunction in de gaten. Ook wanneer hij is gestopt met executen. De return function in dit geval kijkt dus in de parent function, en kan const outer2 ook zien en console loggen. Hij komt daar dus ook bij. Alles in de outerfunction is beschikbaar in de innerfunction. Alles wat in een scope zit, heeft toegang tot wat er in de scopes daarbuiten zit, ook wanneer de outerfunction is gestopt met executing. 

**Nog een makkelijk voorbeeld van Closure:**

``` javascript
Var passed = 3;
Var addTo = function(){
	Var inner = 2;
	Return passed + inner;
}

Console.dir(addTo);
```

Door `dir`, kan je goed zien dat er een closure in de function zit, het geeft je extra informatie over de functie. Je kon ook doen `console.log(addTo());`, dan zou je 5 krijgen. Dit is ook een voorbeeld van Closure. Vanuit de inner function kan je alles van buiten de functie pakken, maar niet andersom. Vanuit de innerfunctie kijkt hij of het daar zit, zit het daar niet in, dan gaat hij naar een functie daarboven (parent functie bijv.), zit ie daar niet dan kijkt ie daar weer boven, etc etc, dus je gaat aldoor een stukje uit die scope vandaan, tot dat je de variabele vindt.

**Nog een voorbeeld van closure.** Stel je hebt twee functies en je wilt ze allebei op hetzelfde moment af laten gaan. (Even iets anders, wat uitleg over setInterval. Voorbeeld: setInterval(timeIt, 500), zegt dat de functie timeIt elke 500 miliseconden uitgevoerd moet worden). Stel je wilt de ene functie om de 500 miliseconden af willen gaan en de ander om de 300 miliseconden, dan kan dit ook door de functie aan te roepen en ze verschillende parameters mee te geven.

**Voorbeeld van wat niet werkt:**

``` javascript
Function rainbow(){
	Unicorn();
	Function Unicorn(){
	}
}

Unicorn ();
```

(Dit kan niet! Want je komt niet in de innerscope. De function Unicorn komt wel bij de outer scopes, maar je kan niet vanuit de outer scopes, op deze manier, bij de inner function komen. Dus dit werkt niet. Unicorn () is out of scope.)

**Voorbeeld van wat wel werkt:**

``` javascript
Function rainbow(){
	Var counter = 0;
	Function Unicorn(){
	}
}

Rainbow();
```

Je hebt nu 1 counter aangemaakt. Maar stel dat je nu twee keer `Rainbow()`; onder de outer function zet, dan heb je twee counters aangemaakt! Dit komt dan in de memory te staan. Elke keer dat je de functie rainbow() aanroept, is er een nieuwe function unicorn() declared en defined. Hierdoor kan je ervoor zorgen dat function rainbow() niet aldoor hetzelfde doet en zich hetzelfde gedraagt, maar ook een keer anders, door het bv. andere parameters mee te geven. Elke keer als je dus een andere parameter meegeeft aan rainbow() reageert ie anders. 

**Nog een voorbeeld:**

``` javascript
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

Bij de regel:
`showPicture(single1.olderThan30(), single1.isMan(), single1.isSmoking());`
Wordt wanneer op de button wordt geklikt, door middel van de addEventListener, onder andere deze regel code uitgevoerd. In de parameters van de functie showPicture, geef je 3 andere functies neer, die na gaan wanneer een conditie waar of niet waar is. showPicture heeft dan weer allerlei if else statements, die ervoor zorgen dat de gebruiker de juiste image te zien krijgt, aan de hand van de ingevulde gegevens. Deze regel is geloof ik ook een Higher Order Function. Je hebt dus in ieder geval vanuit deze functie toegang tot de drie functies die in de parameters meegegeven wordt, maar niet andersom. Eerst moet de button ingeklikt worden, wil de showPicture functie afgaan. 

**Closure = a function being closed in another function. Je kan vanuit de functie de outerfunction variabelen gebruiken, niet andersom.**

<img width="331" alt="Schermafbeelding 2020-03-20 om 12 31 10" src="https://user-images.githubusercontent.com/59669604/77159971-b3178580-6aa6-11ea-8020-6a9e45985ac3.png">

## Hoe zou ik Closure in mijn job story kunnen toepassen?

Het voorbeeld die ik hierboven uitleg, is een goed voorbeeld van hoe ik closure toepas in mijn eigen feature.

``` javascript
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

Maar dat is niet het enige, dit is ook nog een goed voorbeeld waarbij ik closure toepas in mijn eigen project:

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

Hierbij heb ik vanuit beide anonieme functies, toegang tot de variabele die buiten de functie staat. Ik heb dus toegang tot de outer function, dus tot de myFormText en myFormIndex variabelen, maar niet andersom. 

**Meer voorbeelden staan hierboven ook in deze wiki.**

_Bron:_
 
* Closures. (2020, 6 maart). Geraadpleegd op 5 april 2020, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
* Web Dev Simplified. (2019). Learn Closures In 7 Minutes [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=3a0I8ICR1Vg
* The Coding Train. (2015). 9.6: JavaScript Closure - p5.js Tutorial [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=-jysK0nlz7A
* Matroesjka afbeelding: https://www.wish.com/product/5b6c91df3d9e2e12742ad80e?hide_login_modal=true&from_ad=goog_shopping&_display_country_code=NL&_force_currency_code=EUR&pid=googleadwords_int&c=%7BcampaignId%7D&ad_cid=5b6c91df3d9e2e12742ad80e&ad_cc=NL&ad_lang=NL&ad_curr=EUR&ad_price=9.00&campaign_id=8182633582&gclid=Cj0KCQjw-Mr0BRDyARIsAKEFbee3uiWQ6VOwkBQfbl9WPvdwRBWvcA5GeQyrujAPHF24UblTjZTTPpgaAgnuEALw_wcB&share=web
* Pavlutin, D. (2019, 27 november). A Simple Explanation of JavaScript Closures. Geraadpleegd op 10 april 2020, van https://dmitripavlutin.com/simple-explanation-of-javascript-closures/
