Vandaag ben ik verder gegaan met mijn eindopdracht. De data die ik ophaalde was nog niet helemaal opgeschoond dus dat heb ik eerst gedaan. Ik kreeg oogkleuren in de volgende formats: "kleur", "kleur, kleur", "kleur-kleur". Hier wilde ik vanaf, ik wilde alleen "kleur" en "kleur-kleur" voor een mix van twee kleuren. Ook kreeg ik een "unknown" terug voor character-id: 14, ik heb opgezocht wat de oogkleur was van dat character en dat bleek zilver te zijn. 
```
Promise.all(allFetches).then(allePersonen => {
  for (let i = 0; i < allePersonen.length; i++) {
    personenData.push(allePersonen[i]["eye_color"]);
    personenData[i] = personenData[i]
      .replace(", ", "-")
      .replace("unknown", "silver");
  }
  
  personenData.forEach(i => {
    somPerSoort[i] = (somPerSoort[i] || 0) + 1;
  });

  const test = Object.keys(somPerSoort).map(key => {
    return { color: key, amount: somPerSoort[key] };
  });
  testF(test);
});
```
Dit is de code die ik heb gebruikt om allereerst de data op te schonen en opgeschoond te pushen naar een nieuw array. Daarna tel ik in de opgeschoonde array de data op. Tot slot moest ik de data opnieuw formatteren zodat ik het kon gebruiken in D3. Ik kreeg de data in het format 

## Recap

### Wat heb ik gedaan?
- Ik ben begonnen met experimenteren met D3.
- Ik heb onderzoek gedaan naar SVG

### Planning voor morgen
- Verder met D3 uitproberen

