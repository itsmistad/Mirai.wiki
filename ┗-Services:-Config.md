## [ConfigService](https://github.com/itsmistad/Mirai/blob/develop/src/services/config/configService.js)

A service for handling configuration keys and read-only values from the JSON file and MongoDB instance.

### `load()`

**Description**

>Loads the JSON key-values from _all_ of `/config/config.json` and _part_ of `/package.json`.

**Example**

>[See Implementation](https://github.com/itsmistad/Mirai/blob/342487e06958084ae48f8add93fcfa92f5a99550/src/services/rootService.js#L18)

### `async get(entry)`

**Description**

>Attempts to fetch the value of the given [ConfigKeys](https://github.com/itsmistad/Mirai/wiki/%E2%94%97-Services%3A-Config#configkeys) entry using the [MongoDbPersister](https://github.com/itsmistad/Mirai/wiki/%E2%94%97-Services:-MongoDb).

**Example**

>```js
>const configKeys = require('./services/config/configKeys');
>const loggingLevel = await this.root.config.get(configKeys.logging.level); // Returns an integer for "Logging.Level"
>this.root.log.info(`Current logging level: ${loggingLevel}`);
>```

***

## [ConfigKeys](https://github.com/itsmistad/Mirai/blob/develop/src/services/config/configKeys.js)

A list of [ConfigKey](https://github.com/itsmistad/Mirai/blob/342487e06958084ae48f8add93fcfa92f5a99550/src/services/config/configKeys.js#L20) entries for config key values stored in the MongoDB instance.

**Example**

>Below is an example of how you would add a "Cards.MaxAssignees" ConfigKey entry (next to a pre-existing entry). You can read more about the naming convention [here](https://github.com/itsmistad/Mirai/blob/342487e06958084ae48f8add93fcfa92f5a99550/src/services/config/configKeys.js#L4). 

>_Please be sure to write a [migration script](https://github.com/itsmistad/Mirai/wiki/%E2%94%97-Services:-Migrator) for any ConfigKey entries you add!_

>```js
>const configKeys = Object.freeze({
>   logging: {
>     level: new ConfigKey('Logging.Level', 2)
>   },
>   cards: {
>     maxAssignees: new ConfigKey('Cards.MaxAssignees', 10)
>   }
>});
>```