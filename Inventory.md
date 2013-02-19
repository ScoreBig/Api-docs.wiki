##Object: TicketBlock

|Field|Type|Description|
|---|---|---|
|ticket_id|string|your unique ID for this ticket|
|event_id|string|ScoreBig event ID|
|section|string||
|row|string||
|quantity|string||
|start_seat|string||
|end_seat|string||
|odd_even|bool|indicates odd/even seating (e.g. "1,3,5" or "2,4,6")|
|electronic|bool|indicates whether or not eTickets are available for this TicketBlock|
|splits|string|indicates valid splits for this TicketBlock (up to 8)|
|price|decimal||
|notes|string||
|in_hand_date|date|indicates when tickets will be available for delivery|
|expiration_datetime|string|indicates when tickets will be taken off ScoreBig|

##Resource: Get Inventory

This function returns a TicketBlock object for a specific ticket_id.

###URI

|Method|URI|Description|
|---|:---|---|
|GET|/{:version}/tickets/{:ticket_id}|returns TicketBlock identified by ticket_id|
|GET|/{:version}/tickets?ticket_id={:ticket_id}|returns TicketBlock identified by ticket_id|
|GET|/{:version}/tickets?event_={:event_id}|returns listing of TicketBlocks for specific Event|

###Parameters

|Parameter|Occurrence|Description|
|---|---|---|
|api_key|required||
|ticket_id|conditional|your unique ID for this ticket. **required** if event_id is not provided.|
|event_id|conditional|the ScoreBig ID for an event. **required** if ticket_id is not provided.|

###Example #1 (single TicketBlock)

#####_Sample Request_

`http://api.scorebig.com/1/tickets/12345?api_key=abcde`

`http://api.scorebig.com/1/tickets?api_key=abcde&ticket_id=12345`

_note: both URLs represent the same resource: a Ticket with ID '12345'_

#####_Sample Response_

```javascript
{
    "type": "TicketBlock",
    "count": 1,
    "results": [
        {
            "ticket_id": "777",
            "event_id": "00000000-0000-0000-0000-000000000001",
            "section": "MEZ",
            "row": "A",
            "quantity": 4,
            "start_seat": "20",
            "end_seat": "23",
            "odd_even": false,
            "is_ga": false,
            "electronic": false,
            "splits": "1,2,3,4",
            "price": 21,
            "notes": null,
            "in_hand_date": null,
            "expiration_datetime": "1/1/2020 12:00:00 AM"
        }
    ]
}
```

###Example #2 (all TicketBlocks for an Event)

#####_Sample Request_

`http://api.scorebig.com/1/tickets?api_key=abcde&event_id=2234533`

#####_Sample Response_

```javascript
{
    "type": "TicketBlock",
    "count": 3,
    "results": [
        {
            "ticket_id": "777",
            "event_id": "00000000-0000-0000-0000-000000000001",
            "section": "MEZ",
            "row": "A",
            "quantity": 4,
            "start_seat": "20",
            "end_seat": "23",
            "odd_even": false,
            "is_ga": false,
            "electronic": false,
            "splits": "1,2,3,4",
            "price": 21,
            "notes": null,
            "in_hand_date": null,
            "expiration_datetime": "1/1/2020 12:00:00 AM"
        },
        {
            "ticket_id": "888",
            "event_id": "00000000-0000-0000-0000-000000000001",
            "section": "MEZ",
            "row": "B",
            "quantity": 6,
            "start_seat": "20",
            "end_seat": "25",
            "odd_even": false,
            "is_ga": false,
            "electronic": false,
            "splits": "1,2,3,4,5,6",
            "price": 21,
            "notes": null,
            "in_hand_date": null,
            "expiration_datetime": "1/1/2020 12:00:00 AM"
        },
        {
            "ticket_id": "999",
            "event_id": "00000000-0000-0000-0000-000000000001",
            "section": "MEZ",
            "row": "C",
            "quantity": 8,
            "start_seat": "20",
            "end_seat": "27",
            "odd_even": false,
            "is_ga": false,
            "electronic": false,
            "splits": "1,2,3,4,5,6,7,8",
            "price": 21,
            "notes": null,
            "in_hand_date": null,
            "expiration_datetime": "1/1/2020 12:00:00 AM"
        }
    ]
}
```

##Resource: Insert/Update Inventory

This function takes in a listing of your TicketBlocks and imports them into our system. If event ids are provided, it will quickly find the appropriate events and save to blocks to them. Otherwise, the system will attempt to heuristically match TicketBlocks to their corresponding event in our system. This is not a differencing system, so new blocks will be added and existing blocks will be updated. If you delete a block on your side, please make sure to call the DeleteInventory function to remove it from our system so we don't sell it. Merely excluding it from a future import will not remove it from our system.

In order for TicketBlocks to go on sale on our site a significant amount of event and SeatMap data must be entered into our system in advance by our data team. If that has not been done for a given event, any TicketBlocks you import for it will be saved, but will not be attached to an event. This will be indicated in the response to you.

###URI

|Method|URI|Description|
|---|:---|---|
|PUT|/{:version}/tickets/{:ticket_id}|inserts or updates a TicketBlock identified by ticket_id|
|POST|/{:version}/tickets|bulk inserts or updates multiple TicketBlocks|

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

The response will be a list results, one for each TicketBlock, that details what happened to each block.


```javascript
{
    "type" : "TicketResult",
    "count" : 3,
    "results" : [
        {
            "ticket_id" : "777",
            "result" : "Success"
        }, 
        {
            "ticket_id" : "666",
            "result" : "Success"
        }, 
        {
            "ticket_id" : "555",
            "result" : "More than one event was detected.  Try using an explicit Event ID in your request."
        }
    ]
}
```

##Resource: Delete Inventory

This function will take a list of ticketblock ids and remove them from our system immediately.

|Method|URI|Description|
|---|:---|---|
|DELETE|/{:version}/tickets/{:ticket_id}|deletes TicketBlock identified by ticket_id|
|POST|/{:version}/tickets/delete|deletes all TicketBlocks identified by list of ticket_id|

###Request Format

```javascript
{
    ticket_id: [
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
            ticket_id: String, //Your ticketblock id
            result: String //Success, NotFound
        }
    ]
}
```