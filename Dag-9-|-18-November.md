Vandaag heb ik met de hulp van Suwi mijn bestaande filters herschreven en de slider gemaakt.
```
const human = ["blue", "brown", "blue-gray", "hazel"];
const ext = ["yellow", "red", "black", "orange", "pink", "silver", "red-blue", "gold", "green-yellow", "white"];

const colorMap = {
  human: human,
  ext: ext,
  all: [...human, ...ext]
};

function filterData (selectedRace){
  const validColors = colorMap[selectedRace];
  const filtered_data = barChartData.filter(c =>
    validColors.find(vc => vc === c.color)
  );
  return filtered_data;
};

let selectedRace = "all";

d3.select("#filter-allColors").on("change", function () {
  selectedRace = "all";
  update(barChartData); // Update the chart with the filtered data
});

d3.select("#filter-humanColors").on("change", function () {
  selectedRace = "human";
  const filtered_data = filterData(selectedRace);
  update(filtered_data); // Update the chart with the filtered data
});

d3.select("#filter-extraterrestrialColors").on("change", function () {
  selectedRace = "ext";
  const filtered_data = filterData(selectedRace);
  update(filtered_data); // Update the chart with the filtered data
});

d3.select('input[type="range"]').on("change", function () {
  let aantal = this.value;
  const filteredRaceData = filterData(selectedRace);
  const filtered_data = filteredRaceData.filter(d => d.amount >= aantal);
  update(filtered_data); // Update the chart with the filtered data
});
});
```
Dit is de code die ik heb gebruikt om de filters te maken. In mijn vorige versie van de filters had ik de data waarop ik wilde filteren in de filers zelf ge-"hard"-code. Dit is natuurlijk tegen alle principes van Functional programming. Suwi heeft mij dit in laten zien en uitgelegd hoe ik dit anders, ofwel beter, kan doen. Daarnaast heeft Suwi mij ontzettend geholpen met de slider, dit kreeg ik maar niet werkend, wat ik ook probeerde.

## Recap

### Wat heb ik gedaan?
- Ik heb de filters herschreven
- Ik heb de slider werkend gekregen

### Planning voor morgen
- Morgen is de oplevering, voor die tijd moet ik nog even annotaties toevoegen in mijn code

