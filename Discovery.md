#Introduction

The ScoreBig API is a simple REST web service interface with lightweight JSON-formatted responses, providing you the
capability to use many of the functions and data of ScoreBig's platform. This document outlines the API methods
pertinent to event discovery.  If you haven't already, you should go over the basics of the ScoreBig API by reading
the ScoreBig API Introduction documentation.

#Response Objects

##Event

<table>
    <thead>
    <tr>
        <th>
            Property Name
        </th>
        <th>
            Type
        </th>
        <th>
            Description
        </th>
        <th>
            Value Contraints
        </th>
        <th>
            Nullable
        </th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <td>id</td>
        <td>GUID</td>
        <td>ScoreBig's unique identifier for the event.</td>
        <td>&nbsp;</td>
        <td>No</td>
    </tr>
    <tr>
        <td>url</td>
        <td>string</td>
        <td>Your affiliate deep-link URL to the ScoreBig offer page for this event.</td>
        <td>&nbsp;</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>name</td>
        <td>string</td>
        <td>Event name.</td>
        <td>&nbsp;</td>
        <td>No</td>
    </tr>
    <tr>
        <td>local_date_time</td>
        <td>datetime</td>
        <td>The date and time of the event in the local timezone of the venue for the event.
        </td>
        <td>string in the format&nbsp;<code>M/d/YYYY H:MM:SS AM/PM</code></td>
        <td>No</td>
    </tr>
    <tr>
        <td>local_date_time_type</td>
        <td>int</td>
        <td>Determines the level of certainty for the LocalDateTime.</td>
        <td>1 = Known date time, 2 = Known date but time is TBD, 3 = Both time and date are
            TBD</td>
        <td>No</td>
    </tr>
    <tr>
        <td>time_zone</td>
        <td>string</td>
        <td>The timezone name for the event.</td>
        <td>&nbsp;</td>
        <td>No</td>
    </tr>
    <tr>
        <td>venue_id</td>
        <td>GUID</td>
        <td>Id of the venue for this event.</td>
        <td>&nbsp;</td>
        <td>No</td>
    </tr>
    <tr>
        <td>venue</td>
        <td>string</td>
        <td>Name of the venue for this event.</td>
        <td>&nbsp;</td>
        <td>No</td>
    </tr>
    <tr>
        <td>deal_rating</td>
        <td>int</td>
        <td>Determines the level of savings for this event.</td>
        <td>0 = Event is out of stock, 1 = Big savings, 2 = Bigger savings, 3 = Biggest
            savings</td>
        <td>No</td>
    </tr>
    <tr>
        <td>deal_rating_percentage</td>
        <td>int</td>
        <td>The overall percentage savings for this event.</td>
        <td>Returned values are 10, 25, or 50 percent for Big, Bigger, and Biggest savings
            respectively</td>
        <td>No</td>
    </tr>
    <tr>
        <td>performer_Id</td>
        <td>GUID</td>
        <td>The id of the primary performer for this event.</td>
        <td>&nbsp;</td>
        <td>No</td>
    </tr>
    <tr>
        <td>performer</td>
        <td>string</td>
        <td>The name of the primary performer for this event.</td>
        <td>&nbsp;</td>
        <td>No</td>
    </tr>
    <tr>
        <td>categories</td>
        <td>array of Category objects</td>
        <td>The list of categories for this event. Categories have an Id and Name property.
        </td>
        <td>&nbsp;</td>
        <td>No</td>
    </tr>
    <tr>
        <td>is_on_sale</td>
        <td>bool</td>
        <td>Determines whether the event is on sale at ScoreBig.</td>
        <td>&nbsp;</td>
        <td>No</td>
    </tr>
    <tr>
        <td>is_cancelled</td>
        <td>bool</td>
        <td>Determines whether the event has been cancelled.</td>
        <td>&nbsp;</td>
        <td>No</td>
    </tr>
    <tr>
        <td>is_out_of_stock</td>
        <td>bool</td>
        <td>Determines if there are no more tickets available for this event.</td>
        <td>&nbsp;</td>
        <td>No</td>
    </tr>
    <tr>
        <td>rescheduled_from_event_id</td>
        <td>GUID</td>
        <td>The id of the cancelled event that resulted in this event.</td>
        <td>&nbsp;</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>rescheduled_to_event_id</td>
        <td>GUID</td>
        <td>If this event is cancelled, this is the id for the rescheduled event.</td>
        <td>&nbsp;</td>
        <td>Yes</td>
    </tr>
    </tbody>
</table>

#Resources

##Events

Events are the atomic building blocks of ScoreBig.  Events can be searched and filtered.

<table>
    <thead>
    <tr>
        <th>
            <div>Resources</div>
        </th>
        <th>
            <div>Description</div>
        </th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <td>GET events</td>
        <td>Returns available events. Includes the ability to search by keywords and filter by a
            variety of fields.
        </td>
    </tr>
    <tr>
        <td>GET events/{:event_id}</td>
        <td>Returns one specific event.</td>
    </tr>
    </tbody>
</table>

###GET events

<table>
    <tbody>
    <tr>
        <td>Description:</td>
        <td>Returns a list of upcoming events on sale on ScoreBig.com</td>
    </tr>
    <tr>
        <td>Resource:</td>
        <td>Events</td>
    </tr>
    <tr>
        <td>Method:</td>
        <td><code>GET</code></td>
    </tr>
    <tr>
        <td>Resource Path:</td>
        <td><code>/events</code></td>
    </tr>
    <tr>
        <td>Example:</td>
        <td>To get all available events (could take up to 20 seconds to return):
            <code>GET <a href="http://developer.api.scorebig.com/1/events">http://developer.api.scorebig.com/1/events</a></code>
        </td>
    </tr>
    </tbody>
</table>

_Returned Objects: Event_

An array of Event objects will be returned.  If your search yields no events, an empty array with be returned.  See object definitions above for object reference.

_Example Response:_

```javascript
{
  type: "EventResult",
  count: 9,
  results: [ //Array
  { //Event Results
    "id": "00000000-0000-0000-0000-000000000210",
    "url": "/alternative-rock-tickets/radiohead-in-rainbows-11-18-2010/ios-1/sjoAjBYBKQ?ref_tag=aff.api",
    "name": "Radiohead In Rainbows",
    "local_date_time": "1/1/2019 2:30:00 AM",
    "local_date_time_type": 1,
    "time_zone": "America/Los_Angeles",
    "venue_id": "00000000-0000-0000-0000-000000000001",
    "venue": "Staples Center",
   "deal_rating": 0,
   "deal_rating_percentage": 0,
   "performer_id": "00000000-0000-0000-0000-000000000030",
   "performer": "Radiohead",
   "categories": [
     {
       "id": "00000000-0000-0000-0000-000000000300",
       "name": "Music"
     },
     {
       "id": "00000000-0000-0000-0000-000000000301",
       "name": "Alternative Rock"
     }
   ],
   "is_on_sale": true,
   "is_canceled": false,
   "is_out_of_stock": true,
   "rescheduled_from_event_id": null,
   "rescheduled_to_event_id": null
  }],
  ... //And so forth the for other 8 results
}
```

###GET events/{:event_id}

<table>
    <tbody>
    <tr>
        <td>Description:</td>
        <td>Returns the details of a single event.</td>
    </tr>
    <tr>
        <td>Resource:</td>
        <td>Events</td>
    </tr>
    <tr>
        <td>Method:</td>
        <td><code>GET</code></td>
    </tr>
    <tr>
        <td>Resource Path:</td>
        <td><code>/events/{:event_id} where :event_id is the ScoreBig GUID of the event to retrieve</code></td>
    </tr>
    <tr>
        <td>Example:</td>
        <td>
            <code>GET <a href="http://developer.api.scorebig.com/1/events/e595287b-0101-4e4c-b47e-db5f5b15eb29</a></code>
        </td>
    </tr>
    </tbody>
</table>

_Returned Object: Event_

See object definitions above for object reference.

_Example Response:_

```javascript
{
  type: "EventResult",
  count: 9,
  results: [ //Array
    { //Event Results
      "id": "00000000-0000-0000-0000-000000000210",
      "client_id": null,
      "url": "/alternative-rock-tickets/radiohead-in-rainbows-11-18-2010/ios-1/sjoAjBYBKQ?ref_tag=aff.api",
      "name": "Radiohead In Rainbows",
      "local_date_time": "1/1/2019 2:30:00 AM",
      "local_date_time_type": 1,
      "time_zone": "America/Los_Angeles",
      "venue_id": "00000000-0000-0000-0000-000000000001",
      "venue": "Staples Center",
      "deal_rating": 0,
      "deal_rating_percentage": 0,
      "performer_id": "00000000-0000-0000-0000-000000000030",
      "performer": "Radiohead",
      "categories": [
          {
              "id": "00000000-0000-0000-0000-000000000300",
              "name": "Music"
          },
          {
              "id": "00000000-0000-0000-0000-000000000301",
              "name": "Alternative Rock"
          }
      ],
      "is_on_sale": true,
      "is_canceled": false,
      "is_out_of_stock": true,
      "rescheduled_from_event_id": null,
      "rescheduled_to_event_id": null
    }
  ],

  //And so forth the for other 8 results
}
```