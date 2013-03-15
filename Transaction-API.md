The transaction API provides two methods for synchronizing transactional information between your system and ScoreBig's. One is to do it synchronously as the order is happening. This requires a publicly available REST API on your end that conforms to our request/response format. The other option is to use our asynchronous transaction API, polling it periodically to find open orders.

#Synchronous Order System

When a user completed a transaction, we will POST to a url of your choice (Order URL) with

```javascript
{
    order_id: string, //ScoreBig order Id
    ticket_id: string, //your ticket id)
    section: string,
    row: string,
    quantity: number,
    bid: number //Price per ticket paid
}
```

Your system must return with the following:

```javascript
{
    seat_numbers: string, //Comma-separated list of seat numbers
    show_now: boolean, //true if you can ship the tickets immediately
    ship_date: string, //Ship date in the case where ShipNow is false
    eticket_files: string //comma-separated list of base64 PDF files
}
```

Our system will then HTTP POST to your system (Confirmation URL) with the following information:

```javascript
{
    order_id: string, //Our order Id
    ticket_id: string, //Your ticketblock id
    success: boolean, //true if your confirmation was valid
    tracking_number: string //Airbill number if applicable
}
```

#Fulfillment API (Asynchronous Order System)

In the event your system does not support synchronous transaction handling, we allow you to call the Fulfillment API to retrieve orders periodically and act on them if necessary.

##Objects

###Object: Order

|Field|Type|Description|Value Constraints|
|---|---|---|---|
|confirmation_number|string|ScoreBig ID for this order.||
|ticket_id|string|Your unique ID for this ticket.||
|event_id|guid|ScoreBig event ID.||
|event_name|string|Event name.||
|event_date_time|datetime|Event local date/time.|mm/dd/yyyy hh:mm a|
|venue|string|Venue name.||
|section|string|||
|row|string|||
|seats|string|||
|quantity|int||
|price|decimal|Price per ticket||
|status|string|The status of this order.|open, closed, or cancelled|
|delivery_info|deliveryinfo|See Object: DeliveryInfo||

###Object: DeliveryInfo

|Field|Type|Description|Value Constraints|
|---|---|---|---|
|confirmation_number|string|ScoreBig ID for this order.||
|delivery_method|string|How the tickets will be delivered to the customer.|none, ship, email, willcall|
|delivery_date|date|Expected delivery date of the tickets.||
|airbill|airbill|See Object: Airbill||
|e_tickets|array of etickets|See Object: ETicket||


###Object: Airbill

|Field|Type|Description|Value Constraints|
|---|---|---|---|
|tracking_number|string|Tracking number for ship orders.||
|tracking_url|string|URL for tracking the status of the shipment.||
|shipping_label_url|string|URL for the shipping label for ship orders||

###Object: ETicket

|Field|Type|Description|Value Constraints|
|---|---|---|---|
|section|string|Section for this ETicket.||
|row|string|Row for this ETicket.||
|seat|string|Seat for this ETicket.||
|download_url|string|URL for downloading the PDF.||

##Methods

###Method: GetOrders

######Description

Returns all open orders (by default)

######URI

`/orders`

######HTTP Method

`GET`

######Returns

List of Order Objects

######Parameters

|Name|Type|Default|Required|Description|
|---|---|---|---|---|
|api_key|guid||Y|Your unique API key.|
|confirmation_number|string||N|ScoreBig-issued confirmation number.|
|status|string|open|N|Filter by order status.  Valid values are "open", "closed", "cancelled".|
|query|string||N|Free-form search string.  Searches event name.|
|from|string||N|Filter by event dates starting from...|
|to|string||N|Filter by event dates ending on...|

######Sample Request

`GET` `http://api.developer.scorebig.com/1/orders`

######Sample Response

```javascript
{
    "type": "OrderResult",
    "count": 2,
    "results": [
        {
            "confirmation_number": "577693309",
            "ticket_id": null,
            "event_id": "00000000-0000-0000-0000-000000000002",
            "event_name": "San Jose Sharks at LA Kings",
            "event_date_time": "1/2/2020 8:00:00 AM",
            "venue": "Staples Center",
            "section": "2",
            "row": "10",
            "quantity": 4,
            "seats": "1-4",
            "price": 77,
            "notes": null,
            "status": "open",
            "delivery_method": "none",
            "ship_date": null,
            "tracking_number": null,
            "shipping_label_url": null,
            "eticket_url": null        
        },
        {
            "confirmation_number": "967980844",
            "ticket_id": null,
            "event_id": "00000000-0000-0000-0000-000000000005",
            "event_name": "Los Angeles Lakers vs. Los Angeles Clippers",
            "event_date_time": "1/2/2020 8:00:00 AM",
            "venue": "Staples Center",
            "section": "8",
            "row": "10",
            "quantity": 2,
            "seats": "1-2",
            "price": 97,
            "notes": null,
            "status": "open",
            "delivery_method": "none",
            "ship_date": null,
            "tracking_number": null,
            "shipping_label_url": null,
            "eticket_url": null        
        }
    ]
}
```


###Method: GetOrder

######Description

Returns single order identified by confirmation_number

######URI

`/orders/:confirmation_number`

######HTTP Method

`GET`

######Returns

Order Object

######Parameters

|Name|Type|Default|Required|Description|
|---|---|---|---|---|
|api_key|guid||Y|Your unique API key.|
|confirmation_number|string||Y|ScoreBig-issued confirmation number.|

######Sample Request

`GET` `http://api.developer.scorebig.com/1/orders/577693309`

######Sample Response

```javascript
{
    "type": "OrderResult",
    "count": 1,
    "results": [
        {
            "confirmation_number": "577693309",
            "ticket_id": null,
            "event_id": "00000000-0000-0000-0000-000000000002",
            "event_name": "San Jose Sharks at LA Kings",
            "event_date_time": "1/2/2020 8:00:00 AM",
            "venue": "Staples Center",
            "section": "2",
            "row": "10",
            "quantity": 4,
            "seats": "1-4",
            "price": 77,
            "notes": null,
            "status": "open",
            "delivery_method": "none",
            "ship_date": null,
            "tracking_number": null,
            "shipping_label_url": null,
            "eticket_url": null        
        }
    ]
}
```

###Method: ConfirmOrder

######Description

Confirms the order

######URI

`/orders/{confirmation_number}/confirm`

######HTTP Method

`POST`

######Returns

Result, with Message and OrderResult

######Parameters

|Name|Type|Default|Required|Description|
|---|---|---|---|---|
|api_key|guid||Y|Your unique API key.|
|confirmation_number|string||Y|ScoreBig-issued confirmation number.|
|email|string|whatever is defined on your Account|N|If provided, an order notification will be sent.|
|seats|string||Y|Comma-delimited list of seats.|
|ship_now|bool||Y|Indicates if all tickets are ready to ship.|
|ship_date|string||N|Required if ship_now is false. Indicates when tickets will be ready to ship.|
|files|array of UploadETicketForOrderRequest||N|If ship_now is true, you can specify the eTickets in this field, otherwise an airbill will be generated|

######Sample Request

`POST` `http://api.developer.scorebig.com/1/orders/967980844/confirm`

`Content-Type: application/json; charset=utf-8`

```javascript
{
    "confirmation_number": "967980844",
    "seats": "1,2",
    "ship_now": true
}
```

######Sample Response

```javascript
{
    "type" : "Result",
    "count" : 1,
    "results" : [{
            "message" : "Successfully confirmed order.",
            "data" : [{
                    "confirmation_number" : "967980844",
                    "ticket_id" : null,
                    "event_id" : "00000000-0000-0000-0000-000000000005",
                    "event_name" : "Lakers vs. Clippers",
                    "event_date_time" : "1/2/2020 8:00:00 AM",
                    "venue" : "Staples Center",
                    "section" : "8",
                    "row" : "10",
                    "quantity" : 2,
                    "seats" : "1,2",
                    "price" : 97.00,
                    "notes" : null,
                    "status" : "closed",
                    "delivery_method" : "Ship",
                    "ship_date" : "2/28/2013",
                    "tracking_number" : "794866478614",
                    "shipping_label_url" : "https://www.fedex.com/OnlineLabel/login.do?labelUserCdDesc=ScoreBigIn&labelPasswordDesc=WhTJRv65Sz",
                    "eticket_url" : null
                }
            ]
        }
    ]
}
```


###Method: RejectOrder

######Description

Rejects the order, in case you can't fulfill it.

######URI

`/orders/{confirmation_number}/reject`

######HTTP Method

`POST`

######Returns

Result

######Parameters

|Name|Type|Default|Required|Description|
|---|---|---|---|---|
|api_key|guid||Y|Your unique API key.|
|confirmation_number|string||Y|ScoreBig-issued confirmation number.|

######Sample Request

`POST` `http://api.developer.scorebig.com/1/orders/961322005/reject`

`Content-Type: application/json; charset=utf-8`

```javascript
{
    "confirmation_number": "961322005"
}
```

######Sample Response

```javascript
{
    "type" : "Result",
    "count" : 1,
    "results" : ["Successfully rejected order number 961322005."]
}
```

###Method: CreateAirbill

###Method: GetAirbill

######Description

Returns shipping label information for the given order.

######URI

`/orders/:confirmation_number/airbill`

######HTTP Method

`GET`

######Returns

ShippingLabel Object

######Parameters

|Name|Type|Default|Required|Description|
|---|---|---|---|---|
|api_key|guid||Y|Your unique API key.|
|confirmation_number|string||Y|ScoreBig-issued confirmation number.|

######Sample Request

`GET` `http://api.developer.scorebig.com/1/orders/577693309/airbill`

######Sample Response

```javascript
{   
    "type" : "ShippingLabelResult",
    "count" : 1,
    "results" : [{
            "tracking_number" : "794866203161",
            "shipping_label_url" : "https://www.fedex.com/OnlineLabel/login.do?labelUserCdDesc=ScoreBigIn&labelPasswordDesc=sCLhdkmpmp"
        }
    ]
    
}
```