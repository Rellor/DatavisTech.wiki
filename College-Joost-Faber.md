## Async

### Event loop
Een event loop is de motor van javascript. De call stack is de plek waar alle functies die uitgevoerd gaan worden staan. Als ze zijn uitgevoerd gaan ze er ook weer uit.

### Debuggen
bij console f12 kan je via sources breakpoints zetten om te kunnen debuggen. Hierdoor kan je stapje voor stapje door je script. Verder kan je local en een global scope vinden. Dit zou je eventueel ook kunnen gebruiken bij het debuggen van je code. Je hoeft dus niet console.log te gebruiken

### Block scope:
bestaat alleen binnnen een blok (bijvoorbeeld een if statement)
```javascript
if (true) {
const pipo = clown
}
```
### Function scope:
bestaat alleen binnen functie

### Modual scope: 
bepaalde bestanden zijn modules. je kan dus per functie een aparte file aanmaken en die importeren. Alle variabelen in deze module zit dus alleen in dat bestand.

### Verschillende async manieren
`XMLhttp`, `promise`, `fetch` en `async` zijn allemaal `async`. `XML` is het oudste. Een `promise` is hetzelfde als de **XML** alleen is het overzichtelijker door chainen (`.then`). `Fetch` is een **promise** maar dan een stuk simpeler. Je begint met een `.then` om het hele document terug te krijgen en daarna kan je weer verder met een `.then` net zoals een **promise**. Ook werkt `async await` op een **promise**. Het deel `await` zorgt ervoor dat de regel erachter wacht todat de regel erboven uitgevoerd is.

### Handige bron
[platform.html5.org](https://platform.html5.org/) is een site met allemaal soorten browser APIs vanuit de browser.