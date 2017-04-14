If you are using the Chart templates, on the 'Column Selection' page there is an 'Advanced' section that can be opened to allow you to perform some very powerful data manipulations prior to it getting rendered into a chart.  There are two main points to keep in mind at a high level here:

1. this.dataSubscriptionResult holds the data that came back from your data connection.  You can loop through the data in this object many different ways, but the simplest is to do something like this:

```
this.dataSubscriptionResult.forEach(ds => {
  \\ Code goes here
});
```

With this structure you are looping through each row returned in your data connection and assigning the row to 'ds' on each loop.  The line in between the curly braces is where you can work with this row.

2. The object that needs to be populated for the chart to work is this.config.dataSource.  Fusion Charts (the library we license as a part of Bezlio) uses fairly standard structures across all chart types, but there are variations of what is supported per chart.  But all of the simple charts (example, bar basic chart: http://www.fusioncharts.com/dev/chart-attributes.html?chart=bar2d) are just looking for a collection of "label" and "value" to represent the points in the chart.  Like so:

```
data: [
 {
   "label": "Bakersfield Central",
   "value": "880000"
 },
 {
   "label": "Garden Groove harbour",
   "value": "730000"
 }
]
```

So to fill this structure with a column in your data source called 'Name' as the label and a column 'Age' as the value you could do something like this (this is exactly what Bezlio would write it you just picked the columns as opposed to going into the Advanced editor:

```
this.dataSubscriptionResult.forEach(ds => {
  this.config.dataSource.data.push({label: ds['Name'], value: ds['Age']});
});
```

So with this understanding of the basic logic you can extend what the Bezlio interface allows you to do by default.

# Contents

* Adding special events to an Area chart

The FusionCharts gallery (http://www.fusioncharts.com/charts/line-area-charts/) shows an example of an area chart with special events added.  In order to implement this you need add a few additional properties on top of the normal label and value.  Here is an example of adding those properties when the age is over 40 using the prior examples:

```
this.dataSubscriptionResult.forEach(ds => {
  if (ds['Age'] > 40) {
    this.config.dataSource.data.push({label: ds['Name'], value: ds['Age'], displayvalue: 'Over 40'});
  } else {
    this.config.dataSource.data.push({label: ds['Name'], value: ds['Age']});
  }
});
```

* Adding a second series to a chart

We are still in the process of making nice templates to graphically design multi-series charts, but you can actually do it right now using the advanced column selection formulas.  First off, you need to make sure you are using a chart type that supports multi-series.  The easiest way to tell is to go to http://www.fusioncharts.com/dev/getting-started/list-of-charts.html and then look for the types not specifically noted as single series.  So, as an example, lets pick 'Multi-series 2D Single Y Combination Chart (Column + Line + Area)' (this one lets you mash up various chart types onto a single canvas).  You can click on the link on that site to view more details and see the data format that it expects.  But, in summary, this chart type expects that you define a list of categories which will serve as the X-axis and then you add as many data sets as you like giving them a property to tell them what to render as (area, line, etc).  This example is comparing the current year sales (which we have exposed in a column in our data subscription named 'Curr12' versus prior year 'Prior12'.  

```
var monthNames = ["January", "February", "March", "April", "May", "June",
  "July", "August", "September", "October", "November", "December"
];

this.config.dataSource.categories = [];
this.config.dataSource.categories.push({category: []});

this.config.dataSource.dataset = [];
this.config.dataSource.dataset.push({
               seriesname: "Current",
               renderas: "area",
               showValues: 0,
               data: []
});
this.config.dataSource.dataset.push({
               seriesname: "Prior",
               renderas: "line",
               showValues: 0,
               data: []
});

this.dataSubscriptionResult.forEach(ds => {
  this.config.dataSource.categories[0].category.push({label: monthNames[ds['InvMonth']-1]});
  this.config.dataSource.dataset[0].data.push({value: ds['Curr12']});
  this.config.dataSource.dataset[1].data.push({value: ds['Prior12']});
});

```
