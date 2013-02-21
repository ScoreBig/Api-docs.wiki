##Objects

###Object: City

|Field|Type|Description|Value Constraints|Nullable|
|---|---|---|---|---|
|id|string|ScoreBig ID for this city.|3-letter airport code (e.g. LAX)|no|
|name|string|City name.||no|

##Methods

###Method: GetCities

######Description

Gets all cities.

######URI

`/cities`

######HTTP Method

`GET`

######Returns

Array of City objects.

######Parameters

None at this time.

######Sample Request

`GET` `https://api.developer.scorebig.com/1/cities?api_key=12345`

######Sample Response

```javascript
{
    "type" : "SimpleCityResult",
    "count" : 3,
    "results" : [{
            "id" : "ANC",
            "name" : "Alaska"
        }, {
            "id" : "ABQ",
            "name" : "Albuquerque Area"
        }, {
            "id" : "ATL",
            "name" : "Atlanta Area"
        }
    ]
}
```