Vandaag was een hele productieve dag, ik heb mijn barchart na veel moeite werkend gekregen. 
```
// These are just "styling" constantes I use to create and define attributes etc.
const margin = { top: 40, bottom: 10, left: 120, right: 20 };
const width = 800 - margin.left - margin.right;
const height = 600 - margin.top - margin.bottom;

// Creates sources <svg> element
const svg = d3
  .select("body")
  .append("svg")
  .attr("width", width + margin.left + margin.right)
  .attr("height", height + margin.top + margin.bottom);

// Group used to enforce margin
const g = svg
  .append("g")
  .attr("transform", `translate(${margin.left},${margin.top})`);

// Scales setup
const xscale = d3.scaleLinear().range([0, width]);
const yscale = d3.scaleBand().rangeRound([0, height]).paddingInner(0.1);

// Axis setup
const xaxis = d3.axisTop().scale(xscale);
const g_xaxis = g.append("g").attr("class", "x axis");
const yaxis = d3.axisLeft().scale(yscale);
const g_yaxis = g.append("g").attr("class", "y axis");

function update(new_data) {
  // Update the scales with the API data
  xscale.domain([0, d3.max(new_data, d => d.amount)]);
  yscale.domain(new_data.map(d => d.color));
  // Render the axis
  g_xaxis.transition().call(xaxis);
  g_yaxis.transition().call(yaxis);

  // Render the chart with new data

  // DATA JOIN use the key argument for ensurign that the same DOM element is bound to the same data-item
  const rect = g
    .selectAll("rect")
    .data(new_data, d => d.color)
    .join(
      // ENTER
      // new elements
      enter => {
        const rect_enter = enter.append("rect").attr("x", 0);
        rect_enter.append("title");
        return rect_enter;
      },
      // UPDATE
      // update existing elements with new data (if there is any)
      update => update,
      // EXIT
      // elements that aren't associated with data
      exit => exit.remove()
    );

  // ENTER + UPDATE
  // both old and new elements
  rect
    .transition()
    .attr("height", yscale.bandwidth())
    .attr("width", d => xscale(d.amount))
    .attr("y", d => yscale(d.color))
    .attr("class", "glow");

  rect.select("title").text(d => d.amount);
}
```
Dit is de code die ik heb gebruikt om de barchart te tekenen. Ik liep constant tegen problemen aan maar dat bleek te liggen aan een klein foutje in mijn code. Daan Zwarthoed en Stein Bergervoet merkten dit richting het einde van de dag op, dit was een grote opluchting aangezien ik dacht dat ik opnieuw moest beginnen. Ik heb nog geen styling toegevoegd aan de pagina, dat wil ik morgen of overmorgen doen. De volgende stap is om werkende filters te maken zodat mijn barchart responsive is.

## Recap

### Wat heb ik gedaan?
- Ik heb mijn visualisatie gebouwd.

### Planning voor morgen
- Filters toevoegen aan mijn barchart

