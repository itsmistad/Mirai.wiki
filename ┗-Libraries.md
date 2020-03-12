Libraries
===

Below is a list of libraries created for Mirai that are also extractable and usable for other projects if needed. The libraries have no direct dependencies on Mirai, although `notify.js` does rely on `network.js` in-part.

## [`network.js`](https://github.com/itsmistad/Mirai/blob/develop/src/assets/js/dependencies/network.js)

`network.js` is a library that contains abstractions for ajax and socket.io functionality, wrapping the two services into a simple wrapper. Below are a list of the functions it provides and examples of each.

### `on(event, func)`

**Description**
> Defines an expected event for the client's socket.io connection. Any incoming event by the given "event" name will have the event's payload directed to the function `func`. This function will also establish a socket.io connection to the server automatically.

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
> Sends an event with a JSON payload to the client's socket connection with the server. The `func` parameter is an optional callback you may provide. This uses sockiet.io's "emit" under the hood.

**Example**

> ```js
> network.send('SayHelloWorld', {
>     message: 'Hello from the client!'
> }).send('SayHelloWorld', {
>     message: 'Hello from the client - again!' 
> }).send(...)...;
> ```

### `post(route, json, func)`

**Description**
> Invokes $.ajax with a POST request. `success`, `failure`, and `error` all invoke `func` as Mirai has `response` standardized as either "ok" or "err".

**Example**

> ```js
> network.post('/some/route', {
>     message: 'Why hello there'
> }, data => {
>     console.log(data.message);
> });
> ```

### `get(route, json, func)`

**Description**
> Invokes $.ajax with a GET request. `success`, `failure`, and `error` all invoke `func` as Mirai has `response` standardized as either "ok" or "err".

**Example**

> ```js
> network.get('/some/route', {
>     id: 123
> }, data => {
>     console.log(data.user.name);
> });
> ```

***

## [`notify.js`](https://github.com/itsmistad/Mirai/blob/develop/src/assets/js/dependencies/notify.js)

`notify.js` is a handler for both push notifications and on-screen notifications.

### `initSound(name, file)`

**Description**
> Initializes a sound `file` under the specified `name`.

**Example**

> ```js
> notify.initSound('default', '/files/notify.mp3');
> ```

### `initNetwork()`

**Description**
> Initializes a socket.io connection to the server and waits for any "notify.me" events.

**Example**

> ```js
> notify.initNetwork();
> ```

### `me(options, callback)`

**Description**
> Creates an on-screen notification using the provided `options`, invoking the `callback` once the notification appears.

Here are the things you can specify in `options`:

> **Usually changed**

> `header` - the header text.

> `subheader` - the subheader text.

> `body` - the body text.

> `closeButton` - toggles the close button (x in the corner). _Default: true_

> `queue` - toggles whether the notification will appear in the bottom-right corner of the screen or in the center. _Default: false_

> `buttons` - the array of buttons that will appear on the notification. _Default: "OK" button that closes the notification_

> **Usually _not_ changed**

> `targetSelector` - the element to add the notification element to. _Default: "body"_

> `targetMethod` - the method of adding the system should use. _Default: "append" - Options: "prepend" "append" "before" "after"_

> `class` - the list of CSS classes added to the element on creation. _Default: "notify-popup"_

> `timeout` - the duration the notification will stay on the screen before automatically disappearing. 0 = disabled. _Default: 0_

> `fadeOutDuration` - the duration the notification will fade out for while closing. _Default: 400_

> `fadeInDuration` - the duration the notification will fade in for while opening. _Default: 800_

> `layer` - the z-index layer the notification will be created on. _Default: 2000_

> `overlayLayer` - the z-index layer the notification's background overlay will be created on. _Default: 1999_

> `onStartClose` - the function that is invoked when the notification starts closing.

> `onClose` - the function that is invoked when the notification finishes closing.

> `maxInQueue` - the maximum number of notifications that will appear in the bottom-right corner before queueing the rest. _Default: 4_

> `sound` - the sound name the notification will search for and play when opened. _Default: "default"_

#### `buttons`

The following options are properties you should add to a button object when specifying the `buttons` array of `notify.me`:

> `text` - the text that will appear on the button.

> `class` - the CSS classes that will be added to the button element.

> `action` - the function that is invoked when the button is pressed.

> `close` - toggles whether the notification is closed when the button is pressed.

**Example**

> ```js
> notify.me({
>     body: 'Hello world!',
>     buttons: [{
>         text: 'Hello!',
>         close: true
>     }]
> });
> ```

***

## [`contextly.js`](https://github.com/itsmistad/Mirai/blob/develop/src/assets/js/dependencies/contextly.js)

`contextly.js` is a handler for custom theme context menus that allows developers to replace the default right-click menu of any element by calling an extension of a JQueryized element or invoking `contextly.init`.

### `$(___).contextly(options)`
#### `$(___).contextly(options, menuSettings)`
#### `$(___).contextly(containerSelector, options, menuSettings)`

**Description**
> Initializes a contextly menu for the specified jQueryized element using the specified `options`. Both `menuSettings` and `containerSelector`, the selector used to find the element the menu should be added to, are optional.

Here are the things you can specify in `options`:

> `icon` - the CSS class AND filename for the [`lottie`](https://airbnb.io/lottie/#/) JSON file.

> `animateIcon` - toggles whether the `lottie` icon is animated when hovered over. _Default: true_

> `segment` - the initial and final frames (in an array) the icon should loop between when hovered and unhovered. _Default: [0, 14]_

> `text` - the text next to the icon.

> `tooltip` - the tooltip text that appears when the user hovers over this option.

> `action` - the function that is invoked when the user clicks on this option.

Here are the things you can specify in `menuSettings`:

> `minHeight` - the minimum expected height of the context menu. This is used for expansion calculations to ensure the menu doesn't expand outside the browser view. `contextly` _will_ attempt to do this on-the-fly, but specifying a height looks prettier and smoother.

> `minWidth` - the minimum expected width of the context menu. Just like `minHeight`, this is only used for expansion calculations.

**Example**

> ```js
> $('dashboard__full-view').contextly([{
>     icon: 'document',
>     text: 'Create a new card',
> }]);
> ```

### `contextly.init(selector, options)`
#### `contextly.init(selector, options, menuSettings)`
#### `contextly.init(selector, containerSelector, options, menuSettings)`

**Description**
> The same as `$(___).contextly(...)`.