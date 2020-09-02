# Consilium Maps

## Summary
This wiki is targeted at developers contributing to this project. Here one will find a break down of project internals: classes used, file structure and similar information.

### Built With

- [Node.js](https://nodejs.org/en/)
- [Dimensions.ai](https://www.dimensions.ai/)
- [D3](https://d3js.org/)


### Debugging
Pre-configured debugging configurations for VSCode come with the project.

## Key Features

### Concept
Consilium Maps is an exploratory tool that uses the [Dimensions.ai](https://www.dimensions.ai/) dataset. Cornerstone of this project is the leadlag function. The leadlag function is capable of determining the offset of two frequencies. In other words, the leadlag function determines how much one frequency needs to be translated in order to be aligned with the other.

* * *

## Project Structure

<details><summary>server</summary>
<p>
<b>The node folder is your working directory for the project</b>
</p>
<ul>
<li>
<details><summary>app.js</summary>
<b>Main File</b>
<p>
This file sets up the server.

<b>Notable Info:</b>
<ul>
<li>Uses dotenv</li>
</ul>
</p>
</details>
</li>
<li>
<details><summary>routes.js</summary>
<b>Routing File</b>
<p>
This file is responsible for routing.

<b>Notable Info:</b>
<ul>
<li>Uses two files, erudit.js and queries.js</li>
</ul>
</p>
</details>
</li>
<li>
<details><summary>queries.js</summary>
<b>Dimensions.ai Query File</b>
<p>
This file is responsible querying Dimensions.ai, if you need to add any features involving Dimensions add to this file.

<b>Notable Info:</b>
<ul>
<li>The API key for Dimensions.ai updates every 24 hours, therefore there is an ENV variable that keeps track of when the server needs to query for a new API key</li>
<li>There is a 30 query limit per minute for Dimensions.ai, timer.incrementCalls() is responsible for delaying queries if we have reached our limit. Please add it to all your new API functions that query Dimensions.ai</li>
</ul>
</p>
</details>
</li>
<li>
<details><summary>geolocation.js</summary>
<b>Map loading</b>
<p>
This file is responsible for loading the geographic data from a json file and serving it.
</p>
</details>
</li>
<li>
<details><summary>apicallrestrict.js</summary>
<b>Dimensions Limit Timer Tracker</b>
<p>
This file is responsible for keeping track of how many queries to Dimensions.ai we have done in the last minute.

<b>Notable Info:</b>
<ul>
<li>This file exports the class but given that we only have one key, it might be better to export a singleton</li>
<li>Only create one class per API key</li>
</ul>
</p>
</details>
</li>
</details>
<details><summary>static</summary>
<p>
<b>Frontend</b>
</p>
<ul>
<details><summary>map.js</summary>
<b>Main Entry Point</b>
<p>
This file is responsible for setting up the frontend.
</p>
</details>
</li>
<li>
<details><summary>leadlag.js</summary>
<b>Lead Lag Function</b>
<p>
This is responsible for the lead lag function.
</p>
</details>
</li>
<li>
<details><summary>components.js</summary>
<b>Frontend Components</b>
<p>
This file all of the frontend features in their own classes.

<b>Notable Info:</b>
<ul>
<li>MapObj is the composition class</li>
<li>Any new feature class should be added to the MapObj</li>
<li>Use the constructor to initialize your components</li>
<li>OnScrubberSelection, OnScrubberResize, OnDataUpdateSTDGraph, OnHoverCountryToolTip. These are your main hooks in the MapObj</li>
</ul>
</p>
</details>
</li>
</details>

## Code Supporting Key Features

## Main Panel
![](images/panel.PNG)

## Canada Output Graph
![](images/standardDeviationGraph.PNG)

```javascript
class STDGraph {
  constructor(size, data, parentID, margin = null) {
  }
  reset() {
  } //removes graph from DOM

  updateData(data) {
  } // call this when there is more Canada data, this will invoke a render call
  render() {
  } // renders graph to DOM
  onScrubberResize(selection) {
  }// adjusts deadzone to prevent brush from going beyond its selection

  onScrubberBrushed(selection) {
  }//prevents brush from entering the deadzone
}
```
## Event Graphs

![](images/eventGraph.PNG)

```javascript
class EventGraph {
  constructor(
    size,
    data,
    parentID,
    eventName,
    title = null,
    color = null,
    margin = null
  ) {

  }
  reset() {
  }//removes graph from DOM

  setColor(color) {
  }//set eventgraph block color

  updateData(data, value, color = null) {
  }//update position for the event graph

  createScrubberLines(position) {
  }//creates lines inline with the Scrubber on the Canada Output Graph
  render() {
  }//initial render not necessary to call if you call updateData

  updateColor(color) {
  }//call this when the legend color scale changes
}
```

## Glyphs

![](images/glyphButtons.PNG)
```javascript
class MetricButtonGroup {
  constructor(dataObject, scrubber, deviationCountry, stdGraph, svg) {

  }
  reset() {

  }//resets to default button clicked

  highlightDefault() {
  }//highlights default color
  deviationCountryClick() {

  }//default glyph function
  setInstitutions(institutes) {
  }//reference to the institutions on the map

  deviationToWorld() {
  }//sets institutions size relative to world output

  async paperCitations() {
  }//sets institutions size relative to institution's citations

  consistency() {
  }//in house metric for the paper output consistency over the span of the years selected

  async funding() {
  }//gets funding for all of the institution's papers
  async getPaperCitations() {
  }//gets the citations for all of the institutions

  standardDeviation(values) {
  }//standard devation
  async query(route, params) {
  }//utility query function
}
```

## Recommended

![](images/recommendedAnalysis.PNG)
```javascript
class RecommendedKeywords {
  constructor(parent, submission) {

  }

  async getRecommended(callback) {

  }//gets recommended data from server

  async putRecommended(recommended) {

  }// if new recommended values appear send to server
}
```
## Legend
![](images/legend.PNG)
```javascript
legend: {
    onColorChange(callback) {
    },//callback that gets called when the color scale has changed
    setKeyword(keyword) {

    },//sets keyword being displayed in legend
    setDate(date) {

    },//sets date being displayed in legend
    raise() {
    },//raises legend above everything else in the svg

    visualize(colorScale, svg) {

    },//render function
    swatchClick() {

    },//handles when swatch is clicked for changing map color scale
    updateColorScaleYears(colorScale) {
    },//updates the color scale
  },
```
## Countries and Institutions

![](images/countries.PNG)

```javascript
class Institutions {
  /**
   *
   * @param {Element} svg
   * @param {*} data
   * @param {ColorScale} colorScale
   * @param {MapInteraction} mapInteraction
   * @param {*} projection
   * @param {function(box,d):Tooltip} toolTipFunction
   * @param {function()} afterLoaded
   */
  constructor(
    svg,
    data,
    colorScale,
    mapInteraction,
    projection,
    afterLoaded = null,
    toolTipFunction = null
  ) {
  }

  getLocations(grid_ids, callback) {

  } // async get grid locations for institutions
  render(svg, data, colorScale, mapInteraction) {

  } //render institutions given the new data
  setRadius(scale) {
  } //scale radius of institution glyps
  tick() {
  }// used for collision calculations
  updateColor(colorScale) {
  } //update colorScale for institutions
  destroy() {
  }// remove institutions from DOM
}

class Countries {
  constructor(data) {
  }

  render(svg, projection, onclickCallback) {
  }// renders countries

  color(data, colorScale, missingData) {
  }// sets color for countries
  updateColor(colorScale) {
  }//updates color
  reset(color = "#f5f5f5") {
  }//reset color back to the default
  onHover(callback) {
  }//callback for countries if hovered on, used for tooltip
}
```