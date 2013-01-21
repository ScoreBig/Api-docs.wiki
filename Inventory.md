##SaveInventory

This function takes in a listing of your ticketblocks and imports them into our system. If event ids are provided, it will quickly find the appropriate events and save to blocks to them. Otherwise, the system will attempt to heuristically match ticketblocks to their corresponding event in our system. This is not a differencing system, so new blocks will be added and existing blocks will be updated. If you delete a block on your side, please make sure to call the DeleteInventory function to remove it from our system so we don't sell it. Merely excluding it from a future import will not remove it from our system.

In order for ticketblocks to go on sale on our site a significant amount of event and seatmap data must be entered into our system in advance by our data team. If that has not been done for a given event, any ticketblocks you import for it will be saved, but will not be attached to an event. This will be indicated in the response to you.

###Request Format

```javascript
{
    tickets: [
    {
        id: String, //Your ticketblock id
        eventId: String, //Optional. If you have an id for this event, pass this in for improved performance
        eventDateTime: String, //Local event date time, in the format of MM-dd-yyyy hh:mm zz
        isElectronic: Boolean, //Whether or not e-tickets are available
        inHandDate: String, //Optional, the date the listing can be shipped
        venue: String, //Venue name. Please use current name of the venue
        
        venueAddress: String, //Optional. Can improve event matching if provided
        venueCity: String, //Optional. Can improve event matching if provided
        venueState: String, //Optional. Can improve event matching if provided
        
        section: String,
        row: String,
        quantity: Number,
        startSeat: String,
        endSeat: String,
        splits: String, //Comma-separated list of valid splits, i.e. 2,3,4,6,8. Max split is 8.
        price: Number, //Your price for the ticket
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