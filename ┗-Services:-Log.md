## [LogService](https://github.com/itsmistad/Mirai/blob/develop/src/services/logService.js)

A service for logging a variety of messages by type to the console and database.

### `log(tag, message, colorTag = '')`

**Description**

>Logs the given `message` to the console using the [`colorTag`](https://github.com/itsmistad/Mirai/blob/342487e06958084ae48f8add93fcfa92f5a99550/src/services/logService.js#L12), prepended with the current timestamp and the given `tag`.

**Example**

>The following code will produce the following message.

>**Code**
>```js
>const log = this.root.log;
>log.log('TEST', 'This is a test message', log.colors.cyan);
>```

>**Message**
>```
>![test message console output](https://i.imgur.com/EP2I00m.png)
>```

### `error(message)`

**Description**

>

**Example**

>```js
>
>```

### `info(message)`

**Description**

>

**Example**

>```js
>
>```

### `debug(message)`

**Description**

>

**Example**

>```js
>
>```