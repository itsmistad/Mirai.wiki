## [MongoDbPersister](https://github.com/itsmistad/Mirai/blob/develop/src/services/persisters/mongoDbPersister.js)

A persister service for handling all MongoDB-related transactions.

### `connect()`

**Description**

>Attempts to connect to the MongoDB instance (local or remote) using the information and credentials provided in the `/config/config.json` file.

>Returns a Promise. Resolution contains an object with a `done()` callback and a `mirai` database connection. Rejection contains the error message and exception.

**Example**

>```js
>this.connect().then(db => {
>   db.mirai.collection('users').insertOne({
>     name: 'John Doe'
>   }).then(res => {
>     db.done(); // This callback is very crucial. Without it, the connection stays live.
>     this.log.info(`Successfully inserted! ID: ${res.insertedId}`);
>   }).catch(() => this.root.log.error('Failed to insert item.');
>});
>```

### `get(collection, id)`

**Description**

>Retrieves an object from the specified `collection` using the specified `id`.

>Returns a Promise. Resolution contains the object with the specified `id` from the database. Rejection contains the error message.

**Example**

>```js
>const id = '5e337f4cc104af2140ffed61';
>this.root.mongo.get('users', id).then(res => {
>   this.root.log.debug(`Searched for "${id}" and got "${JSON.stringify(res)"`));
>}).catch(err => {
>   this.root.log.error(err);
>});
>```

### `save(collection, data)`

**Description**

>Saves the specified `data` to the specified `collection`.

>Returns a Promise. Resolution contains the id of the inserted object. Rejection contains the error message.

**Example**

>```js
>const obj = {
>   name: 'John Doe'
>};
>this.root.mongo.save('users', obj).then(res => {
>   this.root.log.debug(`Inserted "${JSON.stringify(obj)}" and got "${JSON.stringify(res)"`));
>}).catch(err => {
>   this.root.log.error(err);
>});
>```

### `update(collection, query, data, upsert)`

**Description**

> Updates the `data` of the object with the specified `query` data in the specified `collection`. `upsert` is a boolean flag that (when true) will cause the operation to insert the object if it doesn't exist.

> Returns a Promise. Resolution contains the number of objects modified. Rejection contains the error message.

**Example**

>```js
>const query = {
>   name: 'John Doe'
>};
>const obj = {
>   name: 'John Doe 2.0'
>};
>this.root.mongo.update('users', query, obj, false).then(res => {
>   this.root.log.debug(`Updated the data for query "${JSON.stringify(query)}" and got "${JSON.stringify(res)"`));
>}).catch(err => {
>   this.root.log.error(err);
>});
>```

### `updateMany(collection, query, data, upsert)`

**Description**

> Updates the `data` of the objects with the specified `query` data in the specified `collection`. `upsert` is a boolean flag that (when true) will cause the operation to insert the object if it doesn't exist.

> Returns a Promise. Resolution contains the number of objects modified. Rejection contains the error message.

**Example**

>```js
>const query = {
>   name: 'John Doe'
>};
>const obj = {
>   name: 'John Doe 2.0'
>};
>this.root.mongo.update('users', query, obj, false).then(res => {
>   this.root.log.debug(`Updated the data for query "${JSON.stringify(query)}" and got "${JSON.stringify(res)"`));
>}).catch(err => {
>   this.root.log.error(err);
>});
>```

### `replace(collection, id, data, upsert)`

**Description**

>Replaces the `data` of the object with the specified `id` in specified `collection`. `upsert` is a boolean flag that (when true) will cause the operation to insert the object if it doesn't exist.

>Returns a Promise. Resolution contains the number of objects modified. Rejection contains the error message.

**Example**

>```js
>const id = '5e337f4cc104af2140ffed61';
>const obj = {
>   name: 'John Doe 2.0'
>};
>this.root.mongo.replace('users', id, obj, false).then(res => {
>   this.root.log.debug(`Replaced the data for ID "${id}" and got "${JSON.stringify(res)"`));
>}).catch(err => {
>   this.root.log.error(err);
>});
>```

### `find(collection, data)`

**Description**

>Retrieves the first object that contains the specified `data` in the specified `collection`.

>Returns a Promise. Resolution contains the object. Rejection contains the error message.

**Example**

>```js
>const obj = {
>   name: 'John Doe'
>};
>this.root.mongo.find('users', obj).then(res => {
>   this.root.log.debug(`Searched for "${JSON.stringify(obj)}" and got "${JSON.stringify(res)"`));
>}).catch(err => {
>   this.root.log.error(err);
>});
>```

### `findMany(collection, data)`

**Description**

>Retrieves the array of objects that contain the specified `data` in the specified `collection`.

>Returns a Promise. Resolution contains the array of objects. Rejection contains the error message.

**Example**

>```js
>const obj = {
>   name: 'John Doe'
>};
>this.root.mongo.findMany('users', obj).then(res => {
>   this.root.log.debug(`Searched for "${JSON.stringify(obj)}" and got "${JSON.stringify(res)"`));
>}).catch(err => {
>   this.root.log.error(err);
>});
>```

### `delete(collection, data)`

**Description**

>Deletes the first object that contains the specified `data` in the specified `collection`.

>Returns a Promise. Resolution contains the number of deleted objects (should be 0 or 1 every time). Rejection contains the error message.

**Example**

>```js
>const obj = {
>   name: 'John Doe'
>};
>this.root.mongo.delete('users', obj).then(res => {
>   this.root.log.debug(`Searched for "${JSON.stringify(obj)}" and got "${JSON.stringify(res)"`));
>}).catch(err => {
>   this.root.log.error(err);
>});
>```

### `deleteMany(collection, data)`

**Description**

>Deletes all objects that contain the specified `data` in the specified `collection`.

>Returns a Promise. Resolution contains the number of deleted objects. Rejection contains the error message.

**Example**

>```js
>const obj = {
>   name: 'John Doe'
>};
>this.root.mongo.deleteMany('users', obj).then(res => {
>   this.root.log.debug(`Searched for "${JSON.stringify(obj)}" and got "${JSON.stringify(res)"`));
>}).catch(err => {
>   this.root.log.error(err);
>});
>```