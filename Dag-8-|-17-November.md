Vandaag heb ik gewerkt aan de filters voor mijn barchart. Dit bleek moeilijker dan gedacht. 
```
d3.select("#filter-allColors").on("change", function () {
  const filtered_data = barChartData.filter(
    d =>
      d.color === "blue" ||
      d.color === "yellow" ||
      d.color === "red" ||
      d.color === "brown" ||
      d.color === "blue-gray" ||
      d.color === "black" ||
      d.color === "orange" ||
      d.color === "hazel" ||
      d.color === "pink" ||
      d.color === "silver" ||
      d.color === "red-blue" ||
      d.color === "gold" ||
      d.color === "green-yellow" ||
      d.color === "white"
  );

  update(filtered_data); // Update the chart with the filtered data
});

d3.select("#filter-humanColors").on("change", function () {
  const filtered_data = barChartData.filter(
    d =>
      d.color === "blue" ||
      d.color === "brown" ||
      d.color === "hazel" ||
      d.color === "blue-gray"
  );

  update(filtered_data); // Update the chart with the filtered data
});

d3.select("#filter-extraterrestrialColors").on("change", function () {
  const filtered_data = barChartData.filter(
    d =>
      d.color === "yellow" ||
      d.color === "red" ||
      d.color === "black" ||
      d.color === "orange" ||
      d.color === "pink" ||
      d.color === "silver" ||
      d.color === "gold" ||
      d.color === "green-yellow" ||
      d.color === "white"
  );

  update(filtered_data); // Update the chart with the filtered data
});
```
Dit is de code die ik heb gebruikt om de filters te maken. Dit zijn de oogkleurfilters, deze werken in principe naar behoren. Ik kan nu dus filteren op alle oogkleuren, menselijke oogkleuren en extraterrestriele oogkleuren. De volgende stap was om een slider toe te voegen waarmee ik op aantal kon filteren, dit lukte me niet. Suwi zei dat hij me kon helpen maar ik moest ivm werk naar huis. Morgen is Suwi ook aanwezig en dan zal hij mij hiermee helpen.

Thuis heb ik na werk de styling van mijn pagina in orde gemaakt. Ik heb online een gigantische lap css gevonden die een bewegende sterrenhemel creëert. [hier is de link](https://codepen.io/saransh/pen/LYGbwj).  

## Recap

### Wat heb ik gedaan?
- Ik heb drie van de vier filters gebouwd
- Ik heb de styling van mijn pagina in orde gemaakt

### Planning voor morgen
- Een "aantal" filter bouwen

