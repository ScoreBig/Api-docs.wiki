##Objects

###Object: Performer

|Field|Type|Description|Value Constraints|Nullable|
|---|---|---|---|---|
|id|guid|ScoreBig ID for this performer.||no|
|name|string|Performer name.||no|

##Methods

###Method: GetPerformers

######Description

Gets all performers.

######URI

`/performers`

######HTTP Method

`GET`

######Returns

Array of Performer objects.

######Parameters

None at this time.

######Sample Request

`GET` `https://developer.api.scorebig.com/1/performers?api_key=12345`

Gets all performers (could take up to 20 seconds to return)

######Sample Response

```javascript
{
    "type" : "PerformerResult",
    "count" : 8,
    "results" : [{
            "id" : "00000000-0000-0000-0000-000000000050",
            "name" : "Anaheim Ducks"
        }, {
            "id" : "00000000-0000-0000-0000-000000000999",
            "name" : "Boogaloo Assassins"
        }, {
            "id" : "00000000-0000-0000-0000-000000000997",
            "name" : "Cornmeal"
        }, {
            "id" : "00000000-0000-0000-0000-000000000031",
            "name" : "Foo Fighters"
        }, {
            "id" : "00000000-0000-0000-0000-000000000998",
            "name" : "Los Angeles Dodgers"
        }, {
            "id" : "00000000-0000-0000-0000-000000000020",
            "name" : "Los Angeles Lakers"
        }, {
            "id" : "00000000-0000-0000-0000-000000000321",
            "name" : "Place Holder"
        }, {
            "id" : "00000000-0000-0000-0000-000000000030",
            "name" : "Radiohead"
        }
    ]
}
```