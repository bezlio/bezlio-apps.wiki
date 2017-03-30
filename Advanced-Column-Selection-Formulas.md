If you are using the Chart templates, on the 'Column Selection' page there is an 'Advanced' section that can be opened to allow you to perform some very powerful data manipulations prior to it getting rendered into a chart.  There are two main points to keep in mind at a high level here:

1. this.dataSubscriptionResult holds the data that came back from your data connection.  You can loop through the data in this object many different ways, but the simplest is to do something like this:

this.dataSubscriptionResult.forEach(ds => {
\\ Code goes here
});

With this structure you are looping through each row returned in your data connection and assigning the row to 'ds' on each loop.  The line in between the curly braces is where you can work with this row.

2. The object that needs to be populated for the chart to work is this.config.dataSource.  Fusion Charts (the library we license as a part of Bezlio) uses fairly standard structures across all chart types, but there are variations of what is supported per chart.  But all of the simple charts (example, bar basic chart: http://www.fusioncharts.com/dev/chart-attributes.html?chart=bar2d) are just looking for a collection of "label" and "value" to represent the points in the chart.  Like so:

      `data: [
        {
            "label": "Bakersfield Central",
            "value": "880000"
        },
        {
            "label": "Garden Groove harbour",
            "value": "730000"
        }
      ]`