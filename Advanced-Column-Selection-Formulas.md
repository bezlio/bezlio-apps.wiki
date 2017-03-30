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
