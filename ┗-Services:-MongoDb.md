## [MongoDbPersister](https://github.com/itsmistad/Mirai/blob/develop/src/services/persisters/mongoDbPersister.js)

A persister service for handling all MongoDB-related transactions.

### `connect()`

**Description**

>Attempts to connect to the MongoDB instance (local or remote) using the information and credentials provided in the `/config/config.json` file.

>Returns a Promise. Resolution contains an object with a `done()` callback and a `mirai` database connection. Rejection contains the error message and exception.

**Example**

>```js
>this.connect().then(db => {
>  db.mirai.collection('users').insertOne({
>    name: 'John Doe'
>  }).then(res => {
>    db.done(); // This callback is very crucial. Without it, the connection stays live.
>    this.log.info(`Successfully inserted! ID: ${res.insertedId}`);
>  }).catch(() => this.root.log.error('Failed to insert item.');
>});
>```

### `get(collection, id)`

**Description**

>

**Example**

>```js
>```

### `save(collection, data)`

**Description**

>

**Example**

>```js
>```

### `replace(collection, id, data, upsert)`

**Description**

>

**Example**

>```js
>```

### `find(collection, data)`

**Description**

>

**Example**

>```js
>```

### `findMany(collection, data)`

**Description**

>

**Example**

>```js
>```

### `delete(collection, data)`

**Description**

>

**Example**

>```js
>```

### `deleteMany(collection, data)`

**Description**

>

**Example**

>```js
>```