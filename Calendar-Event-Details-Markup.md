The calendar template allows you to provide markup 'event details' - this is what will show whenever you click on a given event on the calendar.  If this field is left blank, clicking on events will not do anything.  This markup supports any standard HTML interlaced with your data when placed inside of double curly braces.  All of the fields from your query are available here for output.  So, for example, let's say you have a calendar showing upcoming shipments and you would like to show the tracking number when you click on an event, you could do so with markup like the following:

```
<h3>{{event.Title}}</h3>
Your tracking number is: {{event.TrackingNumber}}
```

All fields are prefixed with "event." regardless of what table they came from in your underlying query.