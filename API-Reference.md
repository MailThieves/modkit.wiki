See the Quickstart Guide to get the program up and running. Once it's ready, then you can connect to the WebSocket and start sending Events.

# Events
The way you communicate with the modkit is through `Event`s. An `Event` is a JSON formatted payload that contains a request or information. Events can be sent from either the interface (front end) or the modkit API (backend).

We'll go over how to send/receive events later.

Here's an example of an event that the interface could send to the modkit. This event (Health Check) is just to see if the modkit is running and make sure everything works ok.


If you send this to the modkit API
```json
{
    "kind": "HealthCheck"
}
``` 

it will respond with another event
```json
{
    "kind": "HealthCheck",
    "timestamp": "timestamp goes here",
    "device": null,
    "data": null
}
```

This event just bounces back, with an added timestamp. You can use this event to help diagnose errors.

Note that when sending events to the modkit, the `kind` key is always required. Depending on the event kind, more information (like `device`) may be required as well.

# Sending and Receiving Events
You can use the build in [JavaScript API for WebSockets](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket).

The modkit will accept connections from **clients**. Clients are any device running the interface. This could be a desktop, smartphone, tablet, etc. Each client needs to have a unique identifier so that the modkit can tell them apart. This requires an extra step. We'll need to connect to a **websocket url**, which contains a unique URL specific to that client.

## Getting the WebSocket URL
To get the websocket URL, we'll need to send a GET request to the modkit at the `/register` route. Here's a JavaScript code example on how this can be done. With the modkit server running, run this code in your browsers terminal

```js
var xmlHttp = new XMLHttpRequest();
xmlHttp.open("GET", "localhost:3012/register", false);
xmlHttp.send(null);
let response = JSON.parse(xmlHttp.responseText);
console.log(response);
```