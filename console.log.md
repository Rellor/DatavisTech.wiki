Om te kunnen debuggen kan je console.log() gebruiken. Hiermee kan je vanalles zien in de console. Om ervoor te zorgen dat je zo goed mogelijk een fout kan vinden is het mogelijk om de console.log te stylen. Er bestaan een aantal standaard log methodes. Deze zijn:

```javascript
console.log('console.log');
console.info('console.info');
console.debug('console.debug');
console.warn('console.warn');
console.error('console.error');
```

Per log heb je een verschillende soort stijl. Die stijlen zijn hier te zien:

![log style](https://coderwall-assets-0.s3.amazonaws.com/uploads/picture/file/2099/chrome.jpg)

Ook is het mogelijk om de console log te stijlen via `%c`. Hier is een voorbeeld:
```javascript
console.log('%cThis text will now be blue and large', 'color: blue; font-size: x-large');
```

[Goudoulakis, S. (2020, 7 oktober). Enhance your JS console logging messages (Example). Coderwall. Geraadpleegd op 2 november 2021, van https://coderwall.com/p/m2trga/enhance-your-js-console-logging-messages](https://coderwall.com/p/m2trga/enhance-your-js-console-logging-messages)