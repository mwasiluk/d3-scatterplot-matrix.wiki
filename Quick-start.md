# Quick start

Download [d3.js](d3js.org). This is the only required dependency.  
Add d3-scatterplot.min.js and d3-scatterplot-matrix.min.css from 'dist' folder to your document.  
d3-scatterplot.min.js must be placed after d3.js.


```javascript

var placeholderSelector = "#scatterplot";
var data = [ ... ]; // array of arrays/objects 
var config = { //optional config object
    size: 200,
    guides: true,
    brush: false,
    tooltip: true
};

var plot = new D3ScatterPlotMatrix(placeholderSelector, data, config);  

```

