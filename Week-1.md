In week 1 was ik nog ziek waardoor ik geen lessen heb bijgewoond. Ik heb Roel om wat hulp gevraagd voor uitleg wat nou precies de opdracht was en wat ik moest doen. 

## Maandag
Op maandag heb ik een Github repository aangemaakt voor het vak.
## Dinsdag
Op dinsdag heb ik de eerste bestanden aangemaakt een wat code om het JSON bestand met de data te verwerken.
```js
fetch("./dataset_raw.json")
   .then(function (response) {
     // The JSON data will arrive here
     return response.json();
   })
   .then(function (data) {
     appendData(data);
   })
   .catch(function (err) {
     // If an error occured, it will be catched here
     console.log(err);
   });

   function appendData(data) {
     var mainContainer = document.getElementById("dataset");
     for (var i = 0; i < data.length; i++) {
         // Loops all items of json file to the console 
         console.log(data);
     }
   } 
```
## Zaterdag
Op zaterdag ben ik bezig geweest met het omzetten van de data naar lowercase.
Ik liep in het begin erg vast omdat als ik de data meteen naar een string om te zetten met .toString() kreeg ik alleen objecten terug. Uiteindelijk heb ik het opgelost door stringify te gebruiken. 
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify

```javascript
  function removeCapitals(data) {
    //Data omzetten naar string
    data = JSON.stringify(data)
    if(typeof data === 'string') 
    {
      data = data.toLowerCase();
      console.log(data.split("{"));
      return data;
    } 
    else 
    {
      return data;
    }
  }

```

Ook heb ik nog gekeken of ik de data weer in een array kon krijgen zoals het er eerst uit zag, dat is nog niet helemaal gelukt en hier ga ik volgende week mee verder.

<img src="Images/Screenshot.png">


