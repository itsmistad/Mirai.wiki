Libraries
===
`
Below is a list of libraries created for Mirai that are also extractable and usable for other projects if needed. The libraries have no direct dependencies on Mirai, although `notify.js` does rely on `network.js` in-part.

## [`network.js`](https://github.com/itsmistad/Mirai/blob/develop/src/assets/js/dependencies/network.js)

`network.js` is a library that contains abstractions for ajax and socket.io functionality, wrapping the two services into a simple wrapper. Below are a list of the functions it provides and examples of each.

### `on(event, func)`

**Description**
> Defines an expected event for the client's socket.io connection. Any incoming event by the given "event" name will have the event's payload directed to the function "func'. This function will also establish a socket.io connection to the server automatically.

**Example**

> ```js
> network.on('SayHelloWorld', data => {
>     console.log('Hello world! Data: ' + JSON.stringify(data));
> }).on('DoSomething', data => {
>     // Do something?
> }).on(...)...; 
> ```

### `send(event, json, func)`

**Description**
> Sends an event with a JSON payload to the client's socket connection with the server. 

**Example**

> ```js
> network.send('SayHelloWorld', {
>     message: 'Hello from the client!'
> }, () => {
>     console.log('SayHelloWorld sent successfully!');
> }).send('SayHelloWorld' {
>     message: 'Hello from the client - again!' 
> }), () => {
>     console.log('Sent SayHelloWorld again');
> }).send(...)...;
> ```

### `post(route, json, func)`

**Description**
> ...

**Example**

> ```js
> ```

### `get(route, json, func)`

**Description**
> ...

**Example**

> ```js
> ```

## [`notify.js`](https://github.com/itsmistad/Mirai/blob/develop/src/assets/js/dependencies/notify.js)

`notify.js` is a handler for both push notifications and on-screen notifications.



***

## [`contextly.js`](https://github.com/itsmistad/Mirai/blob/develop/src/assets/js/dependencies/contextly.js)

`contextly.js` is a handler for custom theme context menus that allows developers to replace the default right-click menu of any element.