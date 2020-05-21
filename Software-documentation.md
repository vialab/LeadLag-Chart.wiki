# Client Side
## Introduction
The lead lag map can be broken down into several components, the timeline, the legend, the search bar, the graph view, the institutions, and the countries. Each component plays an important role in the exploration of the dimensions dataset.

## Timeline
The timeline can be found in the bottom right corner of the map underneath the search icon(seen below).

[[https://github.com/vialab/LeadLag-Chart/blob/nodeServer/wiki/timeline.png]]

The timeline is responsible for allowing the user to select years to query. The restrictions for the year selection is there must be more than 1 year and less than 6. To adjust the restrictions change the maxSelection and minSelection member variables for object timeline in components.js.
### Member Variables for timeline Object ../components.js
```javascript
timeline: { 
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
```

Most of these variables are used to control the visualization of the timeline. The currentSelection can be used to get the current year the user has selected. The legend variable is a reference to the legend cmp object. The year is written to the legend therefor the timeline needs a reference to the legend in order to adjust the date. The size depicts the size of the timeline in pixels, the group is the svg element that contains the timeline and the brush is the scrubber.

### on end function for timeline Object ../components.js
```javascript
.on("end", function() {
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
          }
```

The above function is tasked with determining the size of the scrubber. Once the size of the scrubber is calculated it is divided by the scale to get the number of years that the scrubber encompasses. The number of years is stored in the diff variable and then is compared to see if it is less than 2 years or greater than 5. If the scrubber size is greater or less than the restriction the scrubber size is adjusted.

### Brush Snapping to year in timeline Object ../components.js
```       
          let xStart = selection[0];
          let xEnd = selection[1];
          let begin = Math.round(xStart / self.xScale.bandwidth());
          let end = Math.round(xEnd / self.xScale.bandwidth());
          if (self.span.min + end > self.span.max) {
            end -= self.span.min + end - self.span.max;
          }
          d3.select(this)
            .transition()
            .call(self.brush.move, [
              self.scale(self.span.min + begin),
              self.scale(self.span.min + end)
            ]);
          self.currentSelection = {
            min: self.span.min + begin,
            max: self.span.min + end
          };
``` 

The above code is responsible for aligning the brush with the closest years(the brush cannot select partial years). The first block calculates the nearest year range and then invokes self.brush.move passing in the new range as parameters.



# Server Side