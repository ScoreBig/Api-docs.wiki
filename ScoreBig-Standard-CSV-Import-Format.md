|Name|Type|Default|Required|Description|
|---|---|---|---|---|
|Event Name|string||Y|The name of the Event|
|Venue Name|string||Y|The name of the Venue|
|Date|date||Y|The date of the Event (mm/dd/yyyy)|
|Time|date||Y|The local time of the Event (hh:mm am)|
|Section|string||Y|The section|
|Row|string||Y|The row|
|Seat Start|string||Y|The first seat in this block|
|Seat End|string||Y|The last seat in this block|
|Quantity|int||Y|The number of seats in this block|
|Price|decimal||N|The cost of each seat|
|Ticket ID|string||N|Your unique ID for this ticket block|
|Delivery Method|string|ship|N|Delivery method (choose from "ship", "email", "will call")|
|Delivery Cutoff Hours|int|0|N|Hours before event to take tickets off sale|

