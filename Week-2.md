## Maandag
Op maandag heb ik een API gezocht en deze ingeladen in mijn project. Eerst zat ik te kijken naar de film API maar liep daarbij vast doordat je je moest aanmelden voor de website en het vervolgens als nog niet echt werkte. Toen ben ik overgestapt op de Genius API. 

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
Op dinsdag kregen we een gastles van .... over API's en async. Hierna ben ik verder gegaan aan het tonen van alleen de song titels van de API in de console. 