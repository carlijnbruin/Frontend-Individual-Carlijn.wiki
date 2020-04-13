<img width="688" alt="Schermafbeelding 2020-04-12 om 15 19 08" src="https://user-images.githubusercontent.com/59669604/79069754-fbeee280-7cd0-11ea-9803-3410611842f8.png">

# Context :sparkles: 

Context gaat over de ‘this’ method. This staat voor het object dat de huidige functie uitvoert. Als een functie, onderdeel is van een object, heet het een method. Als het method een onderdeel is van een object, refereert het naar het object zelf. 
Als een functie niet in een object staat, dan refereert het naar een global object, wat een window object is in browsers, en global in Node.

Voorbeeld:

``` javascript
Const video = {
        Title: ‘a’,

        Play() {
               Console.log(this);
        }
};

Video.play();
// {title: ‘a’, play: f)
```

Omdat play een functie is in een object, refereert this naar dat object zelf. Als je bv dit toevoegt (onder de huidige functie buiten het object):

``` javascript
Video.stop = function() {
        Console.log(this);
};

Video.stop()
// {title: ‘a’, play: f, stop: f)
````

En deze runt, dan heb je dezelfde uitkomst, omdat ‘stop’ refereert naar het video object. Je hebt er dan dus later in de code wat aan toegevoegd, namelijk: stop.

**Constructor** schrijf je altijd met een Hoofdletter als eerste letter.

Maar als we het gaan hebben over een global functie, dan zou het er zo uitzien:

``` javascript
Const video = {
        Title: ‘a’,
	Play() {
                Console.log(this);
        }
};

Function Video() { 	//constructor
        Console.log(this);
}

Video();
// Window
```


**Aanvulling daarop:**

``` javascript
Const video = {
        Title: ‘a’,
	Play() {
	        Console.log(this);
	}
};

Function Video(title) { 	//constructor
	This.title = title;
	Console.log(this);
}

Const v = new Video(‘a’);

Video();
// Video {title: ‘a’}
```

**New** betekent dat het een nieuw object maakt {}. Daarin geef je in dit geval een title mee en deze vul je met de parameter van de constructor Video. Je voegt de title property toe aan dit lege object. Een regular function, refereert dus altijd als global (window, global). Een functie in object als object (obj).

**Deze code staat volledig los van de const video daarboven.**

## Kort uitgelegd:

Context is dus gerelateerd aan objecten en het refereert naar een object waar een functie bij hoort. Met het keyword ‘this’ kan je refereren naar het object waar de functie bij hoort.  

## Hoe kan ik dit toepassen op mijn job story?

Een voorbeeld die ik zelf heb gemaakt is, doe toepasbaar kan zijn op mijn jobstory:

<img width="1280" alt="Schermafbeelding 2020-04-12 om 14 03 19" src="https://user-images.githubusercontent.com/59669604/79068385-cba24680-7cc6-11ea-8d9d-4375b7e71918.png">

_Bronnen:_

*Object-oriented JavaScript for beginners. (2020, 21 februari). Geraadpleegd op 5 april 2020, van https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Object-oriented_JS
