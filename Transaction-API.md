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
    orderId: string, //Our order Id
    ticketBlockId: string, //Your ticketblock id
    success: boolean, //true if your confirmation was valid
    trackingNumber: string //Airbill number if applicable
}
```

#Asynchronous Order System

In the event your system does not support synchronous transaction handling, we allow you to call this API to retrieve orders periodically and act on them if necessary.

GetOrders

GetOrder

ConfirmOrder

RejectOrder

CreateAirbill

GetAirbill