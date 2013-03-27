#Introduction

The ScoreBig API is a simple REST web service interface with lightweight JSON-formatted responses, providing you the capability to use many of the functions and data of ScoreBig's platform. This document provides comprehensive information for developers to easily and quickly create applications based on ScoreBig's functionality. Anyone can use the API free of charge by simply signing up for access, and it's easy. Read on to find out more...

#Available APIs

- [Category API](https://github.com/ScoreBig/Api-docs/wiki/Category-API)
- [City API](https://github.com/ScoreBig/Api-docs/wiki/City-API)
- [Event API](https://github.com/ScoreBig/Api-docs/wiki/Event-API)
- [Performer API](https://github.com/ScoreBig/Api-docs/wiki/Performer-API)

#APIs In Development
- [Inventory API](https://github.com/ScoreBig/Api-docs/wiki/Inventory-API-(in-development))
- [Fulfillment API](https://github.com/ScoreBig/Api-docs/wiki/Fulfillment-API-(in-development))
- [Webhook API](https://github.com/ScoreBig/Api-docs/wiki/Webhook-API-(in-development))


#Before You Begin

Sound great so far? Here's what you need to start using the ScoreBig API:

* Read our documentation - you'll find everything you need here to get up and running in no time.
* Email us at developer@scorebig.com to get your hands on your API access key. Yeah, we hate filling out forms too!.
* Start writing some code and don't forget to send us a note when it's done so we can check it out!

#The Basic Stuff You Need to Know

The ScoreBig API is implemented as a stateless RESTful web service. For a quick primer on what REST web services are, start here: http://en.wikipedia.org/wiki/REST  

All responses returned by the API calls are in JSON, which is a standards-based lightweight serialization format for data interchange. If you haven't used JSON before, check it out here: http://en.wikipedia.org/wiki/Json

We may support other data formats such as XML in the future, so check back here for API updates.

#Version

The current API Version is 1. The Version number will always be incremented in whole integers. You can access specific versions of the API by providing that version number in your API calls, which are detailed further below.

#Entry Point

The current version of the ScoreBig API is available at: http://api.scorebig.com/1.  Depending on the resource you are accessing, you may be required to access our SSL end point at https://api.scorebig.com/1.

A developer sandbox is also available and its use is highly recommended: http://developer.api.scorebig.com/1 and https://developer.api.scorebig.com/1

#Authentication

The ScoreBig API requires an API key to access which is provided when you sign up for API access. The API key identifies your application to ScoreBig, and is used to track overall call usage. It's passed using the api_key parameter that you will need to supply on every API call.

#Rate limiting

Clients are allowed 10,000 requests per 24-hour period, with a limit of 10 queries per second. If you exceeded the maximum allowed number of calls, our system will return an HTTP 403 Forbidden response, along with a detailed error message indicating why the request was refused. See the section "API Responses" below for further details.

If your application needs more than the allotted amount of calls, contact us at developer@scorebig.com with a description of the application and an estimate on needed call usage. These default rate limits are subject to change at any time, without notice.

#Maintenance Window

ScoreBig deploys new releases to our production environment every three weeks, on Monday nights starting at 11 pm Pacific Time. You can expect that the API is not available to serve requests during this maintenance window which usually lasts up to an hour from the start of deployment. When the API is down, you will receive an HTTP 503 Service Unavailable response code if you attempt to call the API during this time. Your application should handle this response accordingly.

#API Requests

The ScoreBig API uses a RESTful calling style that works with standard HTTP calls. In other words, all calls are just HTTP URLs. Any web programming language (PHP, Ruby, Perl, Python, Java, Objective C, C# to name a few) should be able to make and receive HTTP networking calls, so check out the documentation for your language of choice for more details.

In a RESTful API, each resource or collection of resources is identified by a unique URL, such as:

    http://developer.api.scorebig.com/1/events

It's a bit more complicated than that, however, since every request you make needs to have your API key supplied. Think of this as your user id and password. Since RESTful web services are generally stateless, you need to supply those credentials in every request.

In addition, you must specify which version of the API you'd like to call. As mentioned earlier, this is a simple integer value that gets incremented every time significant changes to the API are made (changes that would break compatibility with existing applications). If you can't keep up with ScoreBig's API changes and don't want to use the latest and greatest version, then you can always supply an earlier version specifier in your call. We'll do our best to keep the older versions of the API hanging around.

So the basic format for any URL to call the ScoreBig API is as follows:

    http://developer.api.scorebig.com/{apiVersion}/{pathToResource}?api_key={:api_key}

A full example of an API call would be the following:

    http://developer.api.scorebig.com/1/events?api_key=0FFA1519-22D6-454E-B2FA-9D9F017D522E

URLs for specific API calls are discussed in more detail in the sections that follow.

The default format for the service is JSON, in order to access the service, make sure the Content-Type (set in the request header) of the request is set to:

    Content-Type: application/json; charset=utf-8

#HTTP Methods

RESTful APIs use standard HTTP methods for actions that can be applied to a resource:

<table>
  <thead>
    <th>Method</th>
    <th>Description</th>
    <th>Status Code</th>
  </thead>
  <tbody>
    <tr>
      <td>GET</td>
      <td>Reads a resource</td>
      <td>HTTP 200 on success</td>
    </tr>
    <tr>
      <td>POST</td>
      <td>Creates a new resource</td>
      <td>HTTP 201 on success</td>
    </tr>
    <tr>
      <td>PUT</td>
      <td>Inserts or Updates a resource</td>
      <td>HTTP 200 on success</td>
    </tr>
    <tr>
      <td>DELETE</td>
      <td>Deletes a resource</td>
      <td>HTTP 200 on success</td>
    </tr>
  </tbody>
</table>

API Responses

All GET API calls will return a JSON response within a standard data structure that also contains additional meta-data:

```javascript
{
     "count":integer,
     "results": [
         { result object }
     ],
     "type":result type
}
```

Where count is the number of results returned, results is the array of the returned objects, and type is the type of the object returned.

For the sake of consistency, the result field will always return an array, even if the number of results returned is 1.

For POST, PUT and DELETE API calls, a status JSON response message will be returned:

```javascript
{
     "type": "Result",
     "results": [{ message: "Event deleted", data: [null] }],
     "count": 1
}
```

#Response Codes

As with all RESTful interfaces, the ScoreBig API uses standard HTTP status codes to indicate success or failure of API calls. Determining the HTTP status code of the returned response is dependent on your toolkit/programming language so consult its documentation for implementation details.

<table>
    <thead>
    <tr>
        <th>
            <div>HTTP Code</div>
        </th>
        <th >
            <div>Message</div>
        </th>
        <th>
            <div>Meaning</div>
        </th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <td>200</td>
        <td>OK</td>
        <td>Success</td>
    </tr>
    <tr>
        <td>201</td>
        <td>Created</td>
        <td>A new resource was successfully created.</td>
    </tr>
    <tr>
        <td>400</td>
        <td>Bad Request</td>
        <td>Your request contains an error, such as passing a string for a parameter that
            expects an integer.</td>
    </tr>
    <tr>
        <td>401</td>
        <td>Unauthorized</td>
        <td>Your request contained an incorrect <code>api_key and/or other authentication
            parameters</code>.</td>
    </tr>
    <tr>
        <td>403</td>
        <td>Forbidden</td>
        <td>The rate limits for your account have been exceeded, the data you're trying to
            access is private, or the method you're using is not allowed for that particular resource.</td>
    </tr>
    <tr>
        <td>404</td>
        <td>Not Found</td>
        <td>The requested resource could not be found or does not correspond to any known
            operation.</td>
    </tr>
    <tr>
        <td>500</td>
        <td>Server Error</td>
        <td>An unexpected error has occurred on our end.</td>
    </tr>
    <tr>
        <td>503</td>
        <td>Service Unavailable</td>
        <td>The ScoreBig API is down for scheduled maintenance; please try again later (this
            should hardly ever happen though!)</td>
    </tr>
    </tbody>
</table>

All responses return a JSON-formatted result body, even for errors. For status codes other than 200 and 201, an error object is returned in the response body, with exact details on the cause of the error. For example:

```javascript
{
    "http_status_code":401,
    "errors": { message: [ "invalid_city_code", "invalid_date_range" ] }
}
```

> What's the difference between a 404 Not Found and a 200 OK with empty results? If you're searching for a specific record, say event BA5965A4-EAF4-44CC-B3A8-011ED7220E73, and it doesn't exist, 404 Not Found is returned. The record wasn't found in our system because it no longer exists (or maybe never even existed). However, if you're searching for a set of events and no listings match your search, 200 OK is returned, but with an empty array in the results field. There's nothing wrong with your request, but there were no matching records found so an empty result is returned.
> 
> While this may seem a bit weird, it makes practical sense: if you use a search engine to find something and no matching results were found, it doesn't return an error page. But if you're trying to access a URL that doesn't exist, a standard 404 error page would be returned. It's likely that your application should behave similarly.

#Error Codes

If an error response is returned, the message field will contains an array of error codes. Each error code meant to be human-readable but can be treated as a constant and used in your application to respond to the error accordingly.  We will explain each call-specific error code later but here are the system wide error codes:

<table>
    <thead>
    <tr>
        <th>
            <div>Error Code</div>
        </th>
        <th>
            <div>Meaning</div>
        </th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <td>invalid_api_key</td>
        <td>The API key used is invalid. Please email developer@scorebig.com for assistance.
        </td>
    </tr>
    </tbody>
</table>