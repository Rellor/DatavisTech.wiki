Ik ben een video gaan kijken over het gebruiken van functional programming. Deze video is: [Learning Functional Programming with Javascript by Anjana Vakil (JSUnconf)](https://www.youtube.com/watch?v=e-5obm1G_FY&t=8s&ab_channel=JSConf) op YouTube.

functional programming is wat minder strikt kwa plaatsing. Je hoeft niet alles in een functie te stoppen.

**voorbeeld:**
```javascript
var name = "Bas"
var greeting = "Hoi, ik ben";
console.log(greeting + name);

functional programming:
function greet(name) {
return "Hoi, ik ben" + name;
}
greet("Bas");
```
het is een stuk overzichtelijker omdat alles in een functie staat.

### Pure functions
een pure functie haalt alleen data uit je code en veranderd er verder niks aan als het niet in de functie staat. Je wilt dat je functie alleen `input` pakt. Daarmee iets doet en het dan als `output` uitstuurt en niks anders.

### Higher order functions
Het gebruiken van functions binnen functions. dus bijvoorbeeld als output.

**voorbeeld:**
```javascript
function makead(ad) {
return function (string) {
return ad + " " + string;
};
}

var coolifier = makead("cool");
coolifier("bord");
output: cool bord
```

Binnen functional programming wil je niet gebruik maken van `iterating`. Dit is het gebruiken van `for` of `while`. In plaats daarvan zou je higher order functions willen gebruiken zoals `map`, `reduce` of `filter`

Als je een data lijst heb en je wil die data veranderen in een bepaalde manier. Als je `map` gebruikt hiervoor kan je elk item nagaan in een keer. Heb je bijvoorbeeld verschillende soorten categorieën maar wil je overal een hoofdletter bij hebben? dan haal je deze allemaal door 1 `map` functie en dan heb je ze allemaal in een keer. 

Wanneer je dit hebt kan je `reduce` gebruiken om alle items die bij elkaar horen bij elkaar te zetten. 

`Filter` kan je gebruiken om te zorgen dat bepaalde categorieën er helemaal niet doorheen komen.

Bij functional programming wil je ook het muteren van data verkomen. En mooi voorbeeld is:
```javascript
kamers =[1, 2, 3];
kamers[2] = 4;
```

Dit is niet goed. 1 omdat er geen `""` staat maar daar gaat het nu niet om. 2 omdat er nu overal `1,2,4` staat. Bij functional programming blijft `1,2,3` globaal het zelfde maar veranderd alleen in de function.

om efficiënt te werken kan je ook gebruik maken van `structural sharing`. Dit houd in dat je bij een array niet steeds een nieuwe maakt maar gebruik maakt van de oude maar er een soort node aan toe voegt. Wat de spreker voorsteld is [Mori](https://swannodette.github.io/mori/). Deze app gebruikt ClojureScript.

Andere apps zijn: [Immutable.js](https://immutable-js.com/), [Underscore](https://underscorejs.org/), [Lodash](https://lodash.com/) en [Ramda](https://ramdajs.com/)