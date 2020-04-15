<img width="688" alt="Schermafbeelding 2020-04-12 om 15 19 08" src="https://user-images.githubusercontent.com/59669604/79069754-fbeee280-7cd0-11ea-9803-3410611842f8.png">

# Context

Context gaat over de ‘this’ method. This staat voor het object dat de huidige functie uitvoert. Als een functie, onderdeel is van een object, heet het een method. Als de method een onderdeel is van een object, refereert het naar het object zelf. Als een functie niet in een object staat, dan refereert het naar een global object, wat een window object is in browsers, en global in Node.

**Voorbeeld:**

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

Omdat `Play()` een functie is in een object, refereert `Console.log(this);` naar dat object zelf. Stel dat je  dit toevoegt (onder de huidige functie buiten het object):

``` javascript
Video.stop = function() {
        Console.log(this);
};

Video.stop()
// {title: ‘a’, play: f, stop: f)
````

En deze runt, dan heb je dezelfde uitkomst, omdat `Video.stop()` refereert naar het video object. Je hebt er dan dus later in de code wat aan toegevoegd, namelijk: stop.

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

Een voorbeeld die ik heb gemaakt en die toepasbaar kan zijn op mijn jobstory:

<img width="1280" alt="Schermafbeelding 2020-04-12 om 14 03 19" src="https://user-images.githubusercontent.com/59669604/79068385-cba24680-7cc6-11ea-8d9d-4375b7e71918.png">

Een ander goed voorbeeld die ik toe heb gepast in mijn job story, is in mijn extra file/repo te zien. De link staat in de **README.md** van deze repository:

```javascript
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

_Bronnen:_

*Object-oriented JavaScript for beginners. (2020, 21 februari). Geraadpleegd op 5 april 2020, van https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Object-oriented_JS
