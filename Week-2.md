## Maandag
Op maandag heb ik een API gezocht en deze ingeladen in mijn project. Eerst zat ik te kijken naar de film API maar liep daarbij vast doordat je je moest aanmelden voor de website en het vervolgens als nog niet echt werkte. Toen ben ik overgestapt op de Genius API. 

Morgen ga ik verder met het tonen van alleen de song titels.

```js
const fetching = fetch("https://genius.p.rapidapi.com/artists/1177/songs?sort=popularity", {
	"method": "GET",
	"headers": {
		"x-rapidapi-host": "genius.p.rapidapi.com",
		"x-rapidapi-key": "0825494c1bmsh1828917831cd0c7p18e3e7jsn3a9c6a86182c"
	}
})

async function geSongsFromAPI() {
    const response =  await fetching;
    //respons omzetten naar json
    const songs = await response.json();
    return songs.response.songs;
  }

  //wanneer klaar met functie dan dit
  geSongsFromAPI().then( songs =>{
  console.log(songs)
})

```

## Dinsdag
Op dinsdag kregen we een gastles van Joost Faber over API's en async. Hierna ben ik verder gegaan aan het tonen van alleen de song titels van de API in de console. 

Een loop gaat nu door alle liedjes heen en stopt de song titels in een array.

<img src="Images/screenshot5.png">

```js
let allSongs = [];

async function geSongsFromAPI() {
    const response =  await fetching;
    //response omzetten naar json
    const songTitle = await response.json();
    const songs = songTitle.response.songs

    //loop door song titels heen en zet deze in een array
    for (let i=0; i < songs.length; i++){
      allSongs.push(songs[i].title);
    }   

    return songs;  
  }

  //wanneer klaar met functie dan dit
  geSongsFromAPI().then( songs => {
  console.log(allSongs.sort());
})
```

## Woensdag
Vandaag ben ik verder gegaan met het opschonen van de data. Ik heb geprobeerd deze data vanuit de string terug in een array te krijgen maar dit kwam er niet mooi uit zien zien. Hierom heb ik besloten de hele functie om te gooien en het op een andere manier te proberen. Ik ben een einde gekomen en hoop het morgen nog mooi in een tabel te krijgen.

```js
function toLowercase(data) {
// loop door de data heen
    for (let i = 0; i < data.length; i++) {
           const dataItem = data[i];
          // loop door alle objecten heen
           for (let j = 0; j < Object.entries(dataItem).length; j++) {
             dataItemVariable = Object.entries(dataItem)[j];
            // vervang vage tekekens en zet alle waardes om naar kleine letters
             dataItemVariable[1] = dataItemVariable[1].toString().replace(/[^a-zA-Z0-9 .-/]/g, '').toLowerCase();
             Object.entries(dataItem)[j] = dataItemVariable;
           }
           console.log(dataItemVariable)
           data[i] = dataItem;

    }
    return data

}
```
## Donderdag
Op donderdag heb ik van Roel peer feedback gekregen op mijn code en wiki. Daarna heb ik de laatste aanpassingen gedaan aan mijn repo en wiki en ben ik verder gegaan met mijn code.

Uiteindelijk kreeg ik alleen alle vragen en antwoorden onder elkaar in een tabel. 
<img src="Images/screenshot4.png">
```js
function toLowercase(data) {
// loop door de data heen
    for (let i = 0; i < data.length; i++) {
           let dataItem = data[i];
          // loop door alle objecten heen
           for (let j = 0; j < Object.entries(dataItem).length; j++) {
             dataItemVariable = Object.entries(dataItem)[j];
            // vervang vage tekekens en zet alle waardes om naar kleine letters
             dataItemVariable[1] = dataItemVariable[1].toString().replace(/[^a-zA-Z0-9 .-/]/g, '').toLowerCase();
             //push data in nieuwe array
             newData.push(dataItemVariable);
           }
    }
    return newData
}
```

Wel heb ik nog geprobeerd deze te scheiden door ze eerst in een placeholder te plaatsen maar daardoor werd het uiteindelijke resultaat alleen maar onduidelijker.

<img src="Images/screenshot2.JPG">
<img src="Images/screenshot3.JPG">

```js
function toLowercase(data) {
// loop door de data heen
    data.forEach(data => {
     
          // loop door alle objecten heen
           for (let j = 0; j < Object.entries(data).length; j++) {
             dataItemVariable = Object.entries(data)[j];
            // vervang vage tekekens en zet alle waardes om naar kleine letters
             dataItemVariable[1] = dataItemVariable[1].toString().replace(/[^a-zA-Z0-9 .-/]/g, '').toLowerCase();
            //push vragen naar placeholder
            vragenHolder.push(dataItemVariable);
           }
           //push vragen in array
           newData.push(vragenHolder);
    });
    console.log(newData);
    return newData

}
```
