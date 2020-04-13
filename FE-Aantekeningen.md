![david-travis-5bYxXawHOQg-unsplash](https://user-images.githubusercontent.com/59669604/77155852-7778bd80-6a9e-11ea-9e66-b0526de197e6.jpg)

k heb al het lees huiswerk van Frontend uitgeprint en gelezen!! Ik heb het uitgeprint en heb de belangrijke dingen daarvan onderstreept, waardoor ik het later terug kan kijken. Dit werkt voor mij beter om te leren dan dat ik nog weer apart aantekeningen hierover ga schrijven.

# Week 1

Tekst editor: VSCode

**HTML** = structuur, geeft semantiek, content layer. (.html)
**CSS** = lay out, uiterlijk, presentation layer. (.css)
**Javascript** = Gedrag, interactief maken, behavior layer. (.js)

These 3 layers together form the basis of a popular approach to building web pages is called progressive enhancement.

**Met klein formaat beginnen met coderen.**

we starten met een eenvoudige bruikbare ervaring, en verrijken de gebruikerservaring stap voor stap wanneer we er zeker van zijn dat browsers deze verrijking ondersteunen.

Artikel: https://fronteers.nl/blog/2015/05/ontwikkelen-met-progressive-enhancement

Ja gaat kijken welke browsers nieuw en oud zijn. Bij die oud zijn en waarbij javascript niet werken, kan je enhancement erin zetten, zodat hij de javascript daar niet in gebruikt, maar het nog wel goed blijft werken met html en css.

`if ('querySelector' in document) {`
    `// enhance the application`
`}`

Wanneer de browser de ‘cutting the mustard test’ wel doorstaat, wordt de javascript ingeladen. De class name ‘enhanced’ wordt aan de html tag toegevoegd. Binnen deze class wordt de enhanced CSS toegevoegd. Javascript afhankelijke controls worden binnen deze class gescoped.

Grid wordt niet overal in ondersteunt (CSS). Daardoor kan je hele layout uit elkaar vallen. Hoe ga je dat oplossen?

**!! In browser: console: CMD shift P – in de console. Typ in: Disable JavaScript (debuggen). Dan kan je zien hoe een website zonder JavaScript is.**

Vaak zitten de **API’s** in de Navigator object. Je kan kijken of de functie het doet in de console.
Bv:

`If(‘geolocation’ in navigator){`
`Console.log(‘doe er iets mee’)`
`}else{`
`Console.log(‘doe iets anders’)`
`}`

Uitkomst: doe er iets mee, bv.

Hiermee kan je kijken of je geolocation op de mobiel hebt. 

Als je t bv niet hebt, kan je screenshot van google maps route maken, ipv live locatie etc geven.

Website: **caniuse.com**. Handige website, welke feature in welke browser gesupport wordt. Opera mini staat bijna altijd op rood, is niet erg. Hierop kan je kijken waarop je progressive enhancement moet toepassen.

Ook handige website hiervoor: mdn. Ook info over API’s etc, extra info. Voorbeelden etc. om je codes zo netjes mogelijk te schrijven.

**Jobstory feature:**
Filter naar personen die je wilt vinden.

Vb: https://www.spaceo.ca/create-a-dating-app-unique-features/

filter progressive enhancement. Het moet ook werken, zonder JS!!!!!! Dat is progressive enhancement. Neeee toch veranderd naar profiel opzetten + inloggen etc.
https://www.iosapptemplates.com/blog/mobile-app-development/mobile-dating-app-features

**Jobstory:**
Ik ben na jaren eindelijk opzoek naar een leuke date en wil mij aan gaan melden voor een datingssite. Hiervoor wil ik een profiel opstellen, zodat anderen mij kunnen vinden, zodat we eventueel met elkaar in contact kunnen komen.

JavaScript 
Typeof 42
Uitkomst: “number”

Typeof typeof 42
Uitkomst: string
i kan je neerzetten als index in for loop.

`Var number = [10, 20, 30, 40];`

`For (var index = 0; index < number.length; index++) {`
	`Console.log(index, number[index]);`
`};`

`Uitkomst: `
`0   10`
`1   20`
`2   30`
`3   40`

`Var number = [10, 20, 30, 40];`

`For (var index = 0; index < number.length; index++) {`
	`setTimeout(function(){`
		`Console.log(index, number[index]);`
	`}, 1000);`
`};`

`Uitkomst: 4.`

Wordt uitgevoerd na 1 sec (1000). De for loop wordt 4 keer geloopt, ivm de 1 sec.
JavaScript wacht niet tot die 1 sec voorbij is om wat te doen. 

**TimeOut** nog even onderzoeken op internet!
**Asychronise** code.

**Huiswerk**: Staat in week 2. Exercise maken, en twee chapters lezen. Beter eerst lezen en dan
maken. https://github.com/cmda-bt/fe-course-19-20/blob/master/week-2.md

Notion is ook een handige app voor notities met codes etc.

# Week 2

`getElementByTagName h1` bv.

**recursion**:
een call naar zichzelf
end state/condition

vb:
`funtion recur(data, tries) {`
	`if(tries ===10){`
		`return data;`
`}`

`If(!data){`
	`Data =[];`
`}`

`Data.push(tries);`

`return recur(data,tries+1);`
`}`

## Job story

Wanneer ik opzoek ga naar een date, wil ik mij kunnen registreren op een datingssite en een profiel aanmaken, zodat ik in in contact kan komen met andere singles en zij met mij.

**Progressive enhancement**

**HTML:**
Gebruiker kan zich registreren en een profiel aanmaken en kan in een lijst profielen van anderen zien. Formulier maken en verzenden. STRUCTUUR

**CSS:**
Gebruiker kan zich door de toegangelijke lay out registreren en een profiel aanmaken en kan swipen door andere profielen heen. LAY OUT

**JavaScript:**
Gebruiker kan zich door de toegangelijke lay out registreren, een profiel aanmaken en deze bewerken en kan swipen door andere profielen heen. Validatie op wachtwoord, te kort bv. Als je ergens bij slide, dat je dan andere profielen krijgt. Je eigen avatar maken bv.
Validatie doen met backend en met frontend dat je de UX er beter van maak, zoals email al in gebruik, etc etc. Helpt om data uit databases te halen. GEDRAG

# Week 3

## Ik heb al het lees huiswerk van Frontend uitgeprint en gelezen!! Ik heb het uitgeprint en heb de belangrijke dingen daarvan onderstreept, waardoor ik het later terug kan kijken. Dit werkt voor mij beter om te leren dan dat ik nog weer apart aantekeningen hierover ga schrijven.

Elke button heeft een event, als je erop klikt, vuurt hij een event af. **Geen onclick gebruiken, maar click.**

`Document.getElementById(‘test-button’)`
`Document.addEventListener(‘click’, function(event) {`
	`Console.log(event)`
`}`

Die event geeft ook aan of je een muis hebt gebruikt of touch.

`Window.addEventListener(‘click’, function(event){`
	`Console.log(‘window: ‘, event);`

Dit is op het **window object**, dus op t hele object, als je op een window klikt. Daarmee kan je zien waarop je klikt in het window. Dus dit is niet enkel op de button. Is handig als je pop-ups hebt. Als je niet op de modal (pop-up) klikt, maar ergens anders in de window, sluit hij. 

**Target.**

**Key up **is als je toets loslaat, **key down** als je toets indrukt.

`Remove eventListener` is belangrijk, anders blijft ie maar doorgaan. functie maken, moet erbij, anders slaat hij die oude reference nog op in het geheugen en blijft hij alsnog doorgaan.

`Function onEventClick(event){`
	`Console.log(event)`
`}`

Als je een `addEventListener` aanmaakt, moet je ‘m ook weer afsluiten.

**`=>` is een function.**

`setTimeout`, voert de functie pas uit na .. mili sec. De rest van de code gaat hij wel alweer uitvoeren, alles onder die functie. 

# Week 5

## Looping:

Een stuk code blijven herhalen, tot dat het aan een bepaalde conditie voldaan is, dus ‘false’ is.



