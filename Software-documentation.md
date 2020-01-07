# Client Side
## Introduction
The lead lag map can be broken down into several components, the timeline, the legend, the search bar, the graph view, the institutions, and the countries. Each component plays an important role in the exploration of the dimensions dataset.

## Timeline
The timeline can be found in the bottom right corner of the map underneath the search icon(seen below).

[[https://github.com/vialab/LeadLag-Chart/blob/nodeServer/wiki/timeline.png]]

The timeline is responsible for allowing the user to select years to query. The restrictions for the year selection is there must be more than 1 year and less than 6. To adjust the restrictions change the maxSelection and minSelection member variables for object timeline in components.js.
### Member Variables for timeline Object ../components.js
` timeline: {
    years: { min: null, max: null },
    maxSelection: 5,
    minSelection: 2,
    legend: null,
    get span() {
      return { min: 1950, max: new Date().getFullYear() };
    },
    size: { width: 506, height: 5 },
    group: null,
    brush: null,
    xScale: null,
    scale: null,
    currentSelection: { min: null, max: null },
`


# Server Side