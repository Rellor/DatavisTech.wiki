### Dag 1: Maandag 25/10/2021
Vandaag de eerste les van het vak gehad. We hebben een formulier ingevuld en op basis van dit formulier zijn we in groepjes opgedeeld. Verder kregen we ook een aantal vragen in dat formulier waarvan uiteindelijk onze eerste dataset is gemaakt. Nu gaat het onze taak zijn om hiervoor een programmaatje te maken om datasets op te schonen. Eerst begon ik met het omzetten van deze dataset naar excel zodat ik kon zien welke soort opschoning ik wil gaan maken door middel van Javascript. Deze bevindingen per vraag had ik genoteerd in mijn Wiki onder het kopje Opschonen dataset. 

_**Check-out:**_ Iedereen zit nog even te zoeken wat ze willen gaan doen. Een paar weten wel al een beetje de richting maar moeten toch nog eventjes kijken. Het gaat wel lekker tot nu toe en het groepje wil elkaar graag helpen.

### Dag 2: Dinsdag 26/10/2021
Vandaag ben ik in de ochtend naar school geweest om de presentatie te bekijken. Dit was even een korte samenvatting van vorig blok maar ik heb toch wel wat handige dingen kunnen noteren. (ZET HIER DE HANDIGE DINGEN) Helaas voelde ik me niet lekker en ben ik na de les naar huis gegaan en ben ik daar gaan uitrusten/slapen.

**_Check-out:_** Deze checkout heb ik helaas gemist vandaag ivm ziekte.

### Dag 3: Woensdag 27/10/2021
Ik ben vandaag niet naar de les geweest omdat ik mij nogsteeds niet goed voelde. Ik ga wel verder met mijn opdracht. Ik heb mijn Node opgezet met EJS. Verder heb ik het voor elkaar gekregen om een JSON file te zetten in mijn website door middel van een require. Het probleem waar ik nu tegenaan loop is dat ik alleen maar [object Object] krijg te staan op de plekken waar de data zou moeten staan. Hier ga ik morgen naar kijken.

_**Check-out:**_ Deze checkout heb ik helaas gemist vandaag ivm ziekte.

### Dag 4: Donderdag 28/10/2021
Vandaag ben ik meteen begonnen met het zien/filteren van de data. Om dit te kunnen doen heb ik een main function aangemaakt waarin ik de vraag heb staan die ik wil filteren. Verder heb ik een kort stukje code gemaakt om de vraag uit de dataset te filteren en die data om te zetten naar kleine letters. Wat nu nog het probleem is is dat alles zonder enter staat op de uitkomst.

Ik ben opnieuw begonnen met mijn functies omdat de code niet binnen functioneel programmeren viel. Nu ben ik met de hulp van Robert een stuk verder en heb ik mijn JSON in kunnen laden. Ik liep steeds vast omdat ik mijn bestand wou fetchen terwijl dit helemaal niet hoeft. Nu heb ik mijn bestand geimport en heb ik door middel van het code voorbeeld en mijn eigen toevoegingen een overzicht gekregen van alle data. Ook zijn de legen vakken gefilterd. Nu wil ik alleen een specifiek antwoord zien.

_**Checkout:**_ Vandaag was niet echt een spannende dag. Het team heeft wel een hoop kunnen doen en ik heb hulp gekregen van Davey. De checkout heb ik gedaan met Davey en Randy.

### Dag 5: Vrijdag 29/10/2021

_**Stand-up:**_ Vandaag is er rond de tijd dat we de stand-up doen niemand van mijn originele groepje aanwezig. Met het groepje waar ik nu mee zit (en gisteren ook de checkout mee deed) hebben we besloten in de ochtend een stand-up te doen ipv een checkout. Randy was gisteren bezig geweest met fetch. Ook heeft hij zijn code gerefactored. Vandaag gaat Randy aan de documentatie zitten (README en WIKI). Davey is bezig geweest met het verwerken van een promise. Ook heeft hij een aantal functies toegevoegd en heeft hij de WIKI geupdate. Hij wil proberen een bar chart te implementeren. Jelle heeft zijn functies dynamisch gemaakt en gaat vandaag een filter functie maken.

Vandaag ga ik proberen om een functie te maken waarmee ik naar lege plekken kijk in de data en deze vul met een bepaalde tekst. Ik weet niet zo goed waar ik moet beginnen dus ik ga eerst nog wat onderzoek doen naar hoe ik dat kan gaan doen. Na wat onderzoek naar console.log voor debugging (LINK NAAR ONDERZOEK) ben ik gaan werken aan de functie. Dit is nu ook gelukt. Waar ik nu alleen tegenaan loop is dat beide filters niet in een keer aangezet kunnen worden. Wanneer dat gebeurt staat het eerste deel goed en werkt het filter ook. Maar bij het 2e deel staat er undefined. Ik denk dat als ik beide filters in een rij kan zetten dat ik dat voorkom. Wat dus nu de volgende stap is het combineren van beide filters in een rij uitkomsten.

### Dag 6: Maandag 01/11/2021
_**Stand-up:**_ met 8 man standup gedaan. Iedereen was goed opweg. We hebben allemaal een API uitgekozen en gaan daar morgen weer mee verder. Ik ben vandaag ook gaan kijken naar API's. Na twijfelen tussen muziek API's en een API voor IMDB had ik toch gekozen voor de meest logische. De Kanye.rest api. Vervolgens heb ik een nieuwe file aangemaakt om de API te testen en te laten zien en op te schonen in mijn console.

Vandaag ben ik op onderzoek uitgegaan naar API's. Na een tijdje kijken en vergelijken vond mij het leuk om de kanye.rest API te gebruiken. Deze API laat elke keer een random Kanye West quote zien als je op een bepaalde knopt klikt. Om deze API te gebruiken moest ik hem fetchen. Dit had ik gelukkig al eerder in het project gedaan dus dit ging eigenlijk best makkelijk. Toen ik de fetch had ben ik verder gegaan met het omzetten van mijn code zodat ik de data kan laten zien en mijn eerste functies al kon gaan implementeren. Ik kreeg beide functies los van elkaar werkend maar had een fout elke keer als ik de functies samen wou voegen. Ik ben voor hulp naar Robert gegaan en samen met hem is het me gelukt om mijn data samen te voegen en in de console te laten zien!

### Dag 7: Dinsdag 02/11/2021
_**Stand-up:**_ Vandaag hebben we een erg korte stand-up gedaan. Iedereen was druk bezig met het verbeteren van hun code of het maken van de wiki.

Vandaag had ik 2 doelen gezet voor mezelf. 1 het omzetten van de console log naar een werkelijke output in de html. Dit is me ook gelukt vandaag! Dit heb ik gedaan door een losse `let newObj = []` aan te maken bovenaan mijn bestand. Deze vul ik vervolgens in een functie eronder met alle filters en gebruik ik dan newObj bij mijn output naar html
  ```javascript
  .then(res => {
      let answer = removeCapitals(res); //Answer is de uitkomst van de functie removeCapitals
      newObj = [...answer] //Answer word verwerkt doormiddel van een Spread syntax (de ...)
      console.log('newObj!!:', newObj); //test of het werkt in de console
      return newObj; //returnen van newObj
      })
```

Vervolgens ben ik onderzoek gaan doen naar de verschillende manieren om [Console.log()](https://github.com/Rellor/DatavisTech/wiki/console.log) te gebruiken. Dit is niet zo zeer een must know maar zou zeker wel van pas kunnen komen bij volgende projecten wanneer ik toch meer wil gaan doen met de console.

### Dag 8: Woensdag 03/11/2021<br>
_**Standup:**_ Iedereen heeft elkaar een peer review gegeven! Verder gaat het over het algemeen goed en lopen we niet ergens tegenaan.

vandaag begonnen met het deployen van mijn app. Voor deployment gebruik ik [Heroku](https://dashboard.heroku.com/login). Het ging wat moeizaam om de boel aan de praat te krijgen dus het had een aantal testen nodig om te kijken of alles goed ging. Uiteindelijk deed het deployen het toen ik mijn port had veranderd naar `const port = process.env.PORT || 3000`. Toen ik een server had kreeg ik direct een foutmelding. Het duurde eerst even voordat ik had gevonden waardoor deze melding nou kwam en toen zag ik het. Ik had `index `geschreven inplaats van `Index`... Gelukkig kon ik daarna wel zien wat ik had gemaakt! Alleen was er weer een fout. Deze had te maken met de style. Die heb ik nu nog over geslagen omdat ik dat minder belangrijk vond dan de functies en het goedzetten van mijn output. Daar ging ik namelijk mee verder. Ik had namelijk wel al output maar die was aan elkaar en dat wil je natuurlijk niet. Tom werkt ook met Node en EJS en hij had het zelfde probleem al gehad. Ik kon met hulp van hem een stukje code schrijven in mijn index om ervoor te zorgen dat alle regels ook werkelijk op een nieuwe regel beginnen.
```html
<div>
  <p>
    <% for (let n = 0; n < datading.length; n++) { %> //var n maken die 0 is. Wanneer de input van datading meer is dan 0 dan een bij n erbij doen
      <%= datading[n] %> <br> //n zetten in datading zodat die per rij 1 word en een br erachter zet en weer opnieuw gaat. Hierdoor loopt de br steeds over de input
    <% } %>
  </p>
</div>
```
nadat dit werkend was ben ik verder gegaan met een nieuwe functie omdat een van de oudere functies niet meer nodig zal zijn bij mijn nieuwe dataset. Deze functie gaat het verwijderen van ? zijn. Om dit te doen heb ik dit stukje code gemaakt:
```javascript
function removeQuestionMarks(obj){ // function removeCapitals aanmaken en obj meegeven
  return obj.map((item) => { // object mappen en daar item vandaan halen
    return item.replaceAll("?", ""); //de data van item pakken en hierin ? zoeken en vervangen met een leeg vak
    console.log('no?:', newObj); //console log als test of het werkt
  });
};
```

Dag 9: Donderdag 03/11/2021<br>
_**Standup:**_ Vandaag was er geen stand-up of checkout geweest. Iedereen ging zijn ding doen en nog hard aan het werk!

Vandaag is de grote dag. Het inlevermoment. Ik ben nog druk bezig geweest met het maken van 2 nieuwe functies voor het weghalen van punten en uitroeptekens. Ook ben ik alles in modules gaan zetten en heb ik mijn code een stuk netter gemaakt kunnen maken doormiddel van die modules.
Om een module te kunnen gebruiken maak ik gebruik van import. Eerst ging het steeds verkeerd totdat ik documentatie zag die mij vertelde dat ik ergens {} omheen moest zetten en toen werkte het! Dit is hoe je de import kan doen:
```javascript
import {removeQuestionMarksModule} from './modules/removeQuestionMarks.js'
```
Verder ziet de nieuwe code op basis van de modules er zo uit:
```javascript
//hoofdfile
.then(res => { outcome1 = removeQuestionMarksModule(res); return outcome1 }) //eerste output pakt de res op, gooit de function eroverheen en gooit outcome1 eruit
.then(res => { outcome2 = removeCapitalsModule(outcome1); return outcome2 }) //tweede output pakt de uitkomst op van de eerste then, gooit de functie eroverheen en gooit outcome2 eruit
//zo gaat het vervolgens door tot outcome 4 waar alle functies in een zitten

//module file
export const removeQuestionMarksModule = obj => obj.map(item => item.replaceAll("?", "")) // ik maak een export aan die removeQuestionMarksModule heet. vervolgens voer ik de oude code uit maar nu zit het allemaal in een regel!
```
Na het maken van deze modules ben ik verder gegaan aan de README en de peer feedback punten.

DEADLINE: 17:00