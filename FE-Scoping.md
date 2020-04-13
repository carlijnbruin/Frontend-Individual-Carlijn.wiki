https://www.sitepoint.com/demystifying-javascript-variable-scope-hoisting/ NOG NAAR KIJKEN

<img width="1000" alt="Schermafbeelding 2020-04-12 om 11 52 56" src="https://user-images.githubusercontent.com/59669604/79065917-2da58080-7cb4-11ea-861d-e7b9a9e4e527.png">

# Scoping :sparkles: 

## Global scope (in de root van de file):

``` javascript
Var number = 10;

Function calc() {
	Return number;
}

Console.log(calc());
//10
```

Of

``` javascript
Console.log(number);
//10
```


## Local scope (in een functie, is alleen te bereiken binnen de functie, dus dan moet je de functie aanroepen):

``` javascript
Function calc() {
	Var number = 10;
	Return number;
}

Console.log(number);
// undefined
```

want console.log staat buiten de function en dan kan hij de number dus niet oproepen.

Maar als je `console.log(calc())` doet

`// 10`

Bron: https://www.youtube.com/watch?v=hTU1OSbnov8&list=TLPQMDcwNDIwMjA4GsLE2MSqTQ&index=1 

## Block scope 

Als je bv. Een conditional statement of loops, wat daarin zit, binnen de curly brackets, is een block scope.

``` javascript
If() {
	Block scope
} else{
	Block scope
}
```

Bij een block statement heb je wel toegang tot wat er tussen de brackets zit, dus toegang tot de block statement. Je hebt dus toegang tot een variabele binnen deze conditional statement, net zoals bij een loop en dat soort dingen.

_Voorbeeld:_

``` javascript
If (1 == 1) {
	Var a = 10;
}

Console.log(a);
// 10
```

## Function scope 

De scope die binnen de curly brackets van een function zit. Dus een local scope van die specifieke function. Zit altijd binnen een functie.

## Let en const

Const kan je later niet veranderen, let wel. De leraar heeft gezegd dat je zoveel mogelijk const moet gebruiken.

_Voorbeeld:_

``` javascript
Const EXAMPLE = 10;
EXAMPLE = 20;
//error
```

**Nadelen van global scope:**

* Als je meerdere functies heb kan je niet dezelfde global variabele naam gebruiken. Elke variabele moet dan een andere naam hebben. In elke functie kan je wel een soort van zelfs local variabele hebben.

* Neemt meer space in van de browser, more resource heavy. Bij local scopes heb je enkel die bepaalde ruimte van de function nodig, wanneer de functie aangeroepen wordt, van alles wat daarin staat = less recource heavy.

## Hoe kan ik dit toepassen op mijn job story?

Wanneer ik een variabele voor veel dingen nodig heb en bijv. ook in functies, dan zou ik een global scope gaan gebruiken. In mijn geval heb ik niet veel global variables nodig, maar voornamelijk local scopes, omdat ik op elementen een functie zet en deze aanroep, die enkel nodig zijn voor dat ene element.

## Hoe heb ik dit toegepast in mijn eigen project?

``` javascript
// bron: https://stackoverflow.com/questions/21336881/how-to-get-the-age-from-input-type-date-using-html-js

const inputDate = document.getElementById("bday");

if (inputDate){																					// indien inputDate op die specifieke html page staat, voer dan de functie uit.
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

Hierbij gebruik ik local variables, omdat ik ze daarbuiten niet meer nodig heb, maar enkel bij de `input type = date`. Daardoor heeft het geen zin voor mij om bv. de `const stringDate` als global scope in mijn code te plaatsen, maar is local goed. Je komt dus alleen bij deze variabele als je iets in de variabele inputDate veranderd. Ik heb de inputDate boven de if statement gezet, omdat JavaScript van boven naar beneden leest. Stel dat ik deze onder de functie pas een waarde mee zou geven, dan kan hij de variabele niet vinden en werkt de functie dus niet, want hij wordt enkel uitgevoerd indien er een variabele inputDate aanwezig is, door middel van de if statement om de addEventListener met functie heen.

**Hier nog een eigen voorbeeld:**

``` javascript
const btn = document.querySelector('button');                   // global scope, overal te gebruiken in de code

btn.addEventListener('click', function(){
  const smoking = document.getElementById('smoking').value      // local scope
  const firstName = document.getElementById('firstname').value; // waarde die in firstname wordt gegeven
  const age = document.getElementById('age').value;             // waarde die in age wordt gegeven
  const gender = document.getElementById('gender').value;       // waarde die in gender wordt gegeven
  single1 = new Single(firstName, age, gender, smoking);        // nieuwe object aanmaken, van het type (class) Single (kan dus bv ook auto zijn), refereert naar de constructor. / closure
  showPicture(single1.olderThan30(), single1.isMan(), single1.isSmoking()); // higher order function - in functie andere functie aanroepen.
  console.log(single1.firstName);
})
```

Hier heb ik ook een global variabele gebruikt, de btn variabele. Vanuit elke functie kan ik hier bij en kan ik deze btn dus gebruiken. Dit is hetzelfde verhaal als het voorbeeld die ik hierboven geef. Je moet eerst de btn een waarde geven, en dan pas kan je er een addEventListener op zetten. Anders ziet JavaScript de button nog niet, en wat er niet is, daar kan hij ook geen addEventListener op plaatsen. Daarnaast zitten er binnen deze functie nog meer variabelen met een getElementById. Deze variabele kan je enkel gebruiken binnen de functie, vanuit buiten de functie, kan je deze variabele niet gebruiken. Dit is dus een goed voorbeeld van local variables. Vanuit buiten, kan je geen variabele van binnen de functie pakken, maar vanuit binnen kan je wel variabele vanuit buiten pakken en gebruiken.

_Bron:_
* mmtuts. (2018a). 17: Let and Const Variables | JavaScript Block Scope and Function Scope | JavaScript Tutorial [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=aK_nuUAdr8E&list=TLPQMDcwNDIwMjA4GsLE2MSqTQ&index=2
* mmtuts. (2018a). 16: JavaScript Scopes | Local Scope and Global Scope in JavaScript | JavaScript Tutorial | mmtuts [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=hTU1OSbnov8&t=1s
* Afbeelding: https://medium.com/better-programming/under-observation-variable-scoping-and-how-it-affects-your-program-9bcdf1b870f1
* Event-handling. (2020, 29 januari). Geraadpleegd op 10 april 2020, van https://codesandbox.io/s/event-handling-ymvr9?file=/src/index.js:24-276
