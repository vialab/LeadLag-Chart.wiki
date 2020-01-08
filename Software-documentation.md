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

Most of these variables are used to control the visualization of the timeline. The currentSelection can be used to get the current year the user has selected. The legend variable is a reference to the legend cmp object. The year is written to the legend therefor the timeline needs a reference to the legend in order to adjust the date. The size depicts the size of the timeline in pixels, the group is the svg element that contains the timeline and the brush is the scrubber.

### on end function for timeline Object ../components.js
` .on("end", function() {
          let selection = d3.event.selection;
          console.log(d3.event.sourceEvent);
          if (!d3.event.sourceEvent || !selection) {
            return;
          }
          //calculate the difference of the beginning and end of the scrubber
          let diff = Math.round(
            (selection[1] - selection[0]) / self.xScale.bandwidth()
          );
          //check if the scrubber was resized larger than the max selection which is 5
          if (diff > self.maxSelection) {
            selection[0] +=
              (diff - self.maxSelection) * self.xScale.bandwidth();
          }
          //check if the scrubber was resize smaller than the min selection which is 2
          if (diff < self.minSelection) {
            if (
              selection[0] -
                (self.minSelection - diff) * self.xScale.bandwidth() <
              0
            ) {
              selection[1] +=
                (self.minSelection - diff) * self.xScale.bandwidth();
            } else {
              selection[0] -=
                (self.minSelection - diff) * self.xScale.bandwidth();
            }
          }`
The above function is tasked with determining the size of the scrubber relative to the scale. 



# Server Side