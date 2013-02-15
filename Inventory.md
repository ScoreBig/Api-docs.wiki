##Get Inventory (single ticket)

This function returns a Ticket object for the given ticket_id.

###URI

`http://api.scorebig.com/{:version}/tickets/{:ticket_id}`

`http://api.scorebig.com/{:version}/tickets?ticket_id={:ticket_id}`

###Method

`GET`

###Parameters

<table>
<tr>
  <th>Parameter</th>
  <th>Required</th>
  <th>Description</th>
</tr>
<tr>
  <td>api_key</td>
  <td>Required</td>
  <td></td>
</tr>
<tr>
  <td>ticket_id</td>
  <td>Required (if event_id is not provided)</td>
  <td>your unique ID for this ticket</td>
</tr>
</table>

###Sample Request

`http://api.scorebig.com/1/tickets/12345?api_key=abcde`

`http://api.scorebig.com/1/tickets?api_key=abcde&ticket_id=12345`

###Sample Response

```javascript
{
   ticket_id: "12345",
   ...
}
```

##Get Inventory (for an Event)

This function returns a listing of Tickets for a given Event.

###URI

`http://api.scorebig.com/1/tickets?api_key=abcde&event_id={:event_id}`

###Method

`GET`

###Parameters

<table>
<tr>
  <th>Parameter</th>
  <th>Required</th>
  <th>Description</th>
</tr>
<tr>
  <td>api_key</td>
  <td>Required</td>
  <td></td>
</tr>
<tr>
  <td>event_id</td>
  <td>Required</td>
  <td>the ScoreBig ID for an event</td>
</tr>
</table>

###Sample Request

`http://api.scorebig.com/1/tickets/12345`
`http://api.scorebig.com/1/tickets?ticket_id=12345`

###Sample Response

```javascript
{
    tickets: [
        {
            ticket_id: "12345",
        },
        {
            ticket_id: "67890",
        }
    ]
}
```

##Insert/Update Inventory

This function takes in a listing of your ticketblocks and imports them into our system. If event ids are provided, it will quickly find the appropriate events and save to blocks to them. Otherwise, the system will attempt to heuristically match ticketblocks to their corresponding event in our system. This is not a differencing system, so new blocks will be added and existing blocks will be updated. If you delete a block on your side, please make sure to call the DeleteInventory function to remove it from our system so we don't sell it. Merely excluding it from a future import will not remove it from our system.

In order for ticketblocks to go on sale on our site a significant amount of event and seatmap data must be entered into our system in advance by our data team. If that has not been done for a given event, any ticketblocks you import for it will be saved, but will not be attached to an event. This will be indicated in the response to you.

###URI

`http://api.scorebig.com/1/tickets`

###Method

`POST`

###Request Format

```javascript
{
    tickets: [
    {
        ticket_id: String, //Your ticketblock id
        event_id: String, //Optional. If you have an id for this event, pass this in for improved performance
        event_date_time: String, //Local event date time, in the format of MM-dd-yyyy hh:mm zz
        venue: String, //Venue name. Please use current name of the venue        
        venue_address: String, //Optional. Can improve event matching if provided
        venue_city: String, //Optional. Can improve event matching if provided
        venue_state: String, //Optional. Can improve event matching if provided
        section: String,
        row: String,
        quantity: Number,
        start_seat: String,
        end_seat: String,
        odd_even: Boolean, //Specifies if seats are odd/even (e.g. 1,3,5 or 2,4,6)
        splits: String, //Comma-separated list of valid splits, i.e. 2,3,4,6,8. Max split is 8.
        price: Number, //Your price for the ticket
        electronic: Boolean, //Whether or not e-tickets are available
        in_hand_date: String, //Optional, the date the listing can be shipped
        notes: String //Any notes or comments associated with this ticket
        }
    ]
}
```

###Response Format

The response will be a list results, one for each ticketblock, that details what happened to each block.


```javascript
{
    results: [...]  // TODO: provide sample result
}
```

##DeleteInventory

###Request Format

This function will take a list of ticketblock ids and remove them from our system immediately.

```javascript
{
    ticketBlockIds: [
        id: String
    ] //Array of String containing your ticket block ids your wish to delete
}
```

###Response Format

The response will be a list of results, one for each ticketblock, that details what happened while deletion. Common results will be success or not found.

```javascript
{
    results: [
        {
            ticketBlockId: String, //Your ticketblock id
            result: String //Success, NotFound
        }
    ]
}
```