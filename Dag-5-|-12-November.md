Vandaag ben ik begonnen met mijn eindopdracht voor dit vak. Ik wil met de data werken die ik heb vergaard uit de API, hier heb ik vorige week code voor geschreven. De code van vorige week haalt character data op uit SWAPI (een Star Wars API) en schoont dit op. Ik wil de oogkleuren van alle Star Wars characters in kaart brengen en visualiseren. 

Ik ben begonnen met de code van vorige week implementeren in het nieuwe JS bestand, hierna heb ik kleine aanpassingen gemaakt zodat ik de oogkleuren ophaal en opsla. Nu de oogkleuren opgeslagen zijn kan ik een begin maken met de data.

```
let allFetches = [];
let somPerSoort = {};
let personenData = [];


function fetchPeople(id) {
  const url = `https://swapi.dev/api/people/${id}/`;
  return fetch(url).then(response => response.json());
}

let endFetch = 0;

for (let i = 0; endFetch < 5; i++) {
  await fetchPeople(i).then(persoon => {
    if (!persoon.detail) {
      allFetches.push(persoon);
    } else {
      endFetch++;
    }
  });
}
```
Met deze code haal ik de data op uit de API en zet ik het om naar JSON. Aangezien een aantal characters corrupte data bevatten kreeg ik errors me het ophalen. In het tweede stukje code zet ik een max van 5 errors, zolang er minder dan 5 errors terugkomen blijft de forLoop data pushen naar mijn Array.

## Recap

### Wat heb ik gedaan?
- Ik heb een begin gemaakt aan mijn eindopdracht

### Planning voor morgen
- Verder met mijn eindopdracht
- Visualiseren van de data die ik ophaal

