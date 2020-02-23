## [ConfigService](https://github.com/itsmistad/Mirai/blob/develop/src/services/config/configService.js)

A service for handling configuration keys and read-only values from the JSON file and MongoDB instance.

***

### `load()`

**Description**

Loads the JSON key-values from _all_ of `/config/config.json` and _part_ of `/package.json`.

**Example**

[See Implementation](https://github.com/itsmistad/Mirai/blob/342487e06958084ae48f8add93fcfa92f5a99550/src/services/rootService.js#L18)

***

### `async get(entry)`

**Description**

Attempts to fetch the value of the given [ConfigKeys](https://github.com/itsmistad/Mirai/wiki/%E2%94%97-Services%3A-Config/) entry using the [MongoDbPersister](https://github.com/itsmistad/Mirai/wiki/%E2%94%97-Services:-MongoDb).

**Example**

```
const loggingLevel = await this.root.config.get(configKeys.logging.level); // Returns an integer for "Logging.Level"
```

***

## [ConfigKey](https://github.com/itsmistad/Mirai/blob/develop/src/services/config/configKeys.js)

A list of [ConfigKey(https://github.com/itsmistad/Mirai/blob/342487e06958084ae48f8add93fcfa92f5a99550/src/services/config/configKeys.js#L20) entries for config key values stored in the MongoDB instance.
