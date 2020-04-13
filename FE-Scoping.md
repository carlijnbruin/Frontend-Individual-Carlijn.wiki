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

Voorbeeld in mijn individuele project:

``` javascript
// bron: https://stackoverflow.com/questions/21336881/how-to-get-the-age-from-input-type-date-using-html-js

function submitBday(){
  const stringDate = "Jouw verjaardag is op: ";
  let bdateInput = document.getElementById('bday').value;
  let bday = +new Date(bdateInput);
  stringDate += bdateInput + ", jij bent " + ~~ ((Date.now() - bday) / (31557600000)) + ".";
  const theBday = document.getElementById('resultBday');
  theBday.innerHTML = stringDate;
};
```
Hierbij gebruik ik local variables, omdat ik ze daarbuiten niet meer nodig heb, maar enkel bij de `input type = date`. Daardoor heeft het geen zin voor mij om bv. de `const stringDate` als global scope in mijn code te plaatsen, maar is local goed. Je komt dus alleen bij deze variabele als je de functie submitBday aanroept.

Wat ik ook heb gedaan in mijn code is een optel counter, elke keer dat je op de button klikt of drukt:

``` javascript
const myButton = document.getElementById("loveButton");
const myText = document.getElementById("clickText");

let clicked = 0;

myButton.addEventListener("click", function handleClick() {
  clicked++;
  myText.innerText = `Je hebt ${clicked} keer op mij geklikt!`;
});
```

Hier heb ik ook een aantal global variabele gebruikt, de myButton, myText en clicked variabele. Vanuit elke functie kan ik hier dan bij. Stel dat ik vaker de clicked variabele nodig zou hebben, dan kom ik hier zo bij, omdat hij global is.

<img width="288" alt="Schermafbeelding 2020-04-12 om 17 24 45" src="https://user-images.githubusercontent.com/59669604/79072679-97d51a00-7ce2-11ea-96b8-9b66c56e99dc.png">

_Bron:_
* mmtuts. (2018a). 17: Let and Const Variables | JavaScript Block Scope and Function Scope | JavaScript Tutorial [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=aK_nuUAdr8E&list=TLPQMDcwNDIwMjA4GsLE2MSqTQ&index=2
* mmtuts. (2018a). 16: JavaScript Scopes | Local Scope and Global Scope in JavaScript | JavaScript Tutorial | mmtuts [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=hTU1OSbnov8&t=1s
* Afbeelding: https://medium.com/better-programming/under-observation-variable-scoping-and-how-it-affects-your-program-9bcdf1b870f1
* Event-handling. (2020, 29 januari). Geraadpleegd op 10 april 2020, van https://codesandbox.io/s/event-handling-ymvr9?file=/src/index.js:24-276
