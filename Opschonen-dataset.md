Deze week hebben we een dataset die we zelf hebben gemaakt als klas. Deze dataset is nog niet schoon en het is dus onze taak om functies te maken zodat het opschonen een stuk makkelijker gaat bij andere datasets. In het bestand hieronder staan mijn notities per dataset vraag over wat er gedaan zou kunnen worden kwa schoonmaken. Dit maakt het makkelijker voor mij om te kiezen welke functie(s) ik wil gaan maken.

_Ik haal alle rijen uit de dataset en bekijk wat er allemaal aangepast zou moeten worden per rij._

**Rij A Wat is je fav huisdier?** <br>
Er is een rij die dubbel is, Er zijn een paar specifieke soorten huisdier opgenoemd

**Rij B Wat is je oogkleur?** <br>
Er zijn dubbele kleuren, Kleurcodes van maken?

**Rij C Wat is je favoriete windrichting** <br>
Allemaal goed

**Rij D Hoeveel zin heb je in blok tech?** <br>
Allemaal goed

**Rij E Kies zelf of je deze vraag beantwoord.** <br>
Lege vakken, rare tekst

**Rij F Wat is je favoriete datum?** <br>
Datum is erg uit elkaar

**Rij G Wat is je favoriete datum? (in tekst)** <br>
Datums/gebeurtenissen, Rare tekst

**Rij H Wat is je favoriete zuivelproduct** <br>
Het lactose antwoord zou ingekort moeten worden

**Rij I Welke kleur kledingstukken heb je aan?** <br>
Veel verschillende opties in een vak, color codes?

**Rij J Op welke verdieping van TTH studeer je het liefst?** <br>
Tekst en nummers (moeten nummers worden), -1 als antwoord

**Rij K Wat wil je worden als je groot bent?** <br>
paar lege vakken, Antwoorden die korter kunnen of hetzelfde zijn en anders zijn verwoord.

**Rij L Wat zou je vroeger worden toen je groot was?** <br>
Lege vakken, Rare letters

**Rij M Kaas is ook een zoogdier?** <br>
Veel verschillende dingen, Nummers en rare letters

**Rij N Welk merk auto zou je later willen kopen?** <br>
Lege vakken, Auto's zijn opgenoemd en moeten merken worden, "Maakt me niet uit" of "weet ik niet" in een ding zetten

Om deze data te verwerken en op te schonen heb ik 2 functies gemaakt. Het weghalen van hoofdletters en het vervangen van lege vakken.

```javascript
function removeCapitals(obj){ // function removeCapitals aanmaken en obj meegeven
  return obj.map((item) => { // object mappen en daar item vandaan halen
    return item["Wat wil je worden als je groot bent?"] // de item "wat wil je worden.." uit de obj halen
    .toLowerCase(); // de uitkomst van item pakken en dit omzetten naar kleine letters
  });
};

function fillEmptySpots(obj){ // function fillEmptySpots aanmaken en obj meegeven
 return obj.map((item) => { // object mappen en daar item vandaan halen
    let str = item["Wat wil je worden als je groot bent?"]; // de uitkomst van item een string maken en die str noemen
    if (str == "") { // if statement maken dat als str leeg is dan...
      return "leeg"; // het antwoord leeg meegeven als de string leeg is
      console.log('str:',str); // console log str om te kijken of het heeft gewerkt
    } else { // else statement
      return str // de normale uitkomst van str meegeven als het veld niet leeg is
    }
  });
};
```