## [S3Service](https://github.com/itsmistad/Mirai/blob/develop/src/services/persisters/s3Service.js)

A service for handling configuration keys and read-only values from the JSON file and MongoDB instance.

### `get(key, contentEncoding = 'utf-8')`

**Description**

>Retrieves the content of the specified `key` from the "mirai-app" S3 bucket.

**Example**

>```js
>const key = 'fileName';
>this.root.s3.get(key).then(data =>
>   this.root.log.info(`"${key}" contains the following content: ${data}`);
>});
>```

### `save(key, body, contentEncoding = 'utf-8')`

**Description**

>Saves the specified `body` content to the `key` in the "mirai-app" S3 bucket. If the key does not exist, it will be created.

**Example**

>```js
>const key = 'fileName';
>const body = 'content';
>this.root.s3.save(key, body).then(data =>
>   this.root.log.info(`Saved "${key}" with "${body}". Returned "${data}"`);
>});
>```