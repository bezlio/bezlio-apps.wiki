If you are using the calendar template, on the 'Column Selection' page there is an 'Advanced' section that can be opened to allow you to perform some very powerful data manipulations prior to it getting rendered into a calendar.  There are two main points to keep in mind at a high level here:

1. this.dataSubscriptionResult holds the data that came back from your data connection.  You can loop through the data in this object many different ways, but the simplest is to do something like this:

```
this.dataSubscriptionResult.forEach(ds => {
  \\ Code goes here
});
```

With this structure you are looping through each row returned in your data connection and assigning the row to 'ds' on each loop.  The line in between the curly braces is where you can work with this row.

2. The object that needs to be populated for the chart to work is this.config.dataSource.  FullCalendar (the library we include as a part of Bezlio) expects events to come in using the format as per https://fullcalendar.io/docs/event_data/Event_Object.  There are many configurable details, but in general we need to fill in a 'title' start', and 'end' for each event:

```
events: [
    events: [
        {
            title  : 'event1',
            start  : '2010-01-01'
        },
        {
            title  : 'event2',
            start  : '2010-01-05',
            end    : '2010-01-07'
        },
        {
            title  : 'event3',
            start  : '2010-01-09T12:30:00',
            allDay : false // will make the time show
        }
]
```

So to fill this structure with a column in your data source called 'Title' as the label and a column 'Start' as the date you could do something like this (this is exactly what Bezlio would write it you just picked the columns as opposed to going into the Advanced editor:

```
this.dataSubscriptionResult.forEach(ds => {
  this.config.dataSource.data.push({title: ds['Title'], start: ds['Start']});
});
```

So with this understanding of the basic logic you can extend what the Bezlio interface allows you to do by default.

If you find yourself trying to accomplish something and are struggling, please reach out so we can add it as an example here.
