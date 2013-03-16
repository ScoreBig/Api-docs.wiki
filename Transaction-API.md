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

###Object: Delivery

|Field|Type|Description|Value Constraints|
|---|---|---|---|
|confirmation_number|string|ScoreBig ID for this order.||
|delivery_method|string|How the tickets will be delivered to the customer.|none, ship, email, willcall|
|delivery_date|date|Expected delivery date of the tickets.||
|airbill|object:airbill|See Object: Airbill||
|e_tickets|array of object:eticket|See Object: ETicket||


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

`GET` `/orders`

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

`GET` `http://api.developer.scorebig.com/1/orders?api_key=12345`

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
            "status": "open"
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
            "status": "open"
        }
    ]
}
```


###Method: GetOrder

######Description

Returns single order identified by confirmation_number

######URI

`GET` `/orders/:confirmation_number`

######Parameters

|Name|Type|Default|Required|Description|
|---|---|---|---|---|
|api_key|guid||Y|Your unique API key.|
|confirmation_number|string||Y|ScoreBig-issued confirmation number.|

######Sample Request

`GET` `http://api.developer.scorebig.com/1/orders/577693309?api_key=12345`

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
            "status": "open"
        }
    ]
}
```

###Method: ConfirmOrder

######Description

Confirms the order, and returns a Result with Message and OrderResult

######URI

`POST` `/orders/:confirmation_number/confirm`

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
    "api_key": "12345",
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
                    "status" : "closed",
                    "delivery_info" : {
                        "confirmation_number" : "498354397",
                        "delivery_method" : "ship",
                        "delivery_date" : "3/15/2013",
                        "airbill" : {
                            "tracking_number" : "799296771899",
                            "tracking_url" : "<some fedex url>",
                            "shipping_label_url" : "<some fedex url>"
                        },
                        "e_tickets" : []
                    }
                }
            ]
        }
    ]
}
```


###Method: RejectOrder

######Description

Rejects the order, in case you can't fulfill it.  Returns a Result with message.

######URI

`POST` `/orders/:confirmation_number/reject`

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
    "api_key": "12345"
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

###Method: GetDeliveryInfo

######Description

Returns the delivery info for the given order

######URI

`GET` `/orders/:confirmation_number/delivery`

######Parameters

|Name|Type|Default|Required|Description|
|---|---|---|---|---|
|api_key|guid||Y|Your unique API key.|
|confirmation_number|string||Y|ScoreBig ID for this order.|

######Sample Request

`GET` `http://api.developer.scorebig.com/1/orders/577693309/delivery?api_key=12345`

######Sample Response

```javascript
{
    "type": "DeliveryResult",
    "count": 1,
    "results": [
        {
            "confirmation_number": "577693309",
            "delivery_method": "ship",
            "delivery_date": "3/15/2013",
            "airbill": {
                "tracking_number": "799296771899",
                "tracking_url": "<some fedex url>",
                "shipping_label_url": "<some fedex url>"
            },
            "e_tickets": [ ]
        }
    ]
}
```

###Method: GetETickets

######Description

Returns an array of ETicket objects for the given order.

######URI

`GET` `/orders/:confirmation_number/etickets`

######Parameters

|Name|Type|Default|Required|Description|
|---|---|---|---|---|
|api_key|guid||Y|Your unique API key.|
|confirmation_number|string||Y|ScoreBig ID for this order.|

######Sample Request

`GET` `http://api.developer.scorebig.com/1/orders/577693309/etickets?api_key=12345`

######Sample Response

```javascript
{   
    "type" : "ETicketResult",
    "count" : 2,
    "results" : [
        {
            "section" : "301",
            "row" : "16",
            "seats" : "5",
            "download_url" : "<some download url>"
        },
        {
            "section" : "301",
            "row" : "16",
            "seats" : "6",
            "download_url" : "<some download url>"
        }
    ]    
}
```


###Method: CreateAirbill

###Method: GetAirbill

######Description

Returns an AirbillResult object for the given order.

######URI

`GET` `/orders/:confirmation_number/airbill`

######Parameters

|Name|Type|Default|Required|Description|
|---|---|---|---|---|
|api_key|guid||Y|Your unique API key.|
|confirmation_number|string||Y|ScoreBig ID for this order.|

######Sample Request

`GET` `http://api.developer.scorebig.com/1/orders/577693309/airbill?api_key=12345`

######Sample Response

```javascript
{   
    "type" : "AirbillResult",
    "count" : 1,
    "results" : [{
            "tracking_number" : "794866203161",
            "tracking_url" : "<some fedex url>",
            "shipping_label_url" : "<some fedex url>"
        }
    ]    
}
```