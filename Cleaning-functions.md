### Maak alle grote letters klein

```javascript
function removeCapitals(obj){ // function removeCapitals aanmaken en obj meegeven
  return obj.map((item) => { // object mappen en daar item vandaan halen
    return item["Wat wil je worden als je groot bent?"] // de item "wat wil je worden.." uit de obj halen
    .toLowerCase(); // de uitkomst van item pakken en dit omzetten naar kleine letters
  });
};
```

### Vul lege vakken op

```javascript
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

### Haal komma's weg

### Haal vraagtekens weg

### Haal punten weg