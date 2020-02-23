Before reading any further, please be sure you've read all of the [README](https://github.com/itsmistad/Mirai/tree/develop/src/migrations).

## Migrator

**Description**

The `migrator` is not like traditional services in the application. It is not accessed by any point in the codebase other than from migration scripts (which are also not accessed by any point in the codebase other than from the `migrator`). The `migrator` instance is accessible from each script's `up` and `down` functions. Within [this instance](https://github.com/itsmistad/Mirai/blob/develop/src/migrations/migrator.js) is the log instance and the abstractions of all the `mongoDbPersister` functions.

### 

***

## Migration Scripts

**Description**

A migration script is a type of script the `migrator` service looks for in order to execute database modifications. Migration scripts are a way of versioning database changes in a programmatic way. Through versioning, the `migrator` is able to rollback, execute, or skip scripts based on their epoch timestamps. For more information on naming your migration script, please refer back to the [README](https://github.com/itsmistad/Mirai/tree/develop/src/migrations).

**Example**

[See Template](https://github.com/itsmistad/Mirai/blob/develop/src/migrations/scripts/~id-epoch.js)

[See Implementation](https://github.com/itsmistad/Mirai/blob/develop/src/migrations/scripts/22-1581468790.js)

***

### `this.up = async function(m)`

The function the migrator calls when migrating past the current database version. `m` is the `migrator` instance.

### `this.down = async function(m)`

The function the migrator calls when migrating backwards from the current database version. `m` is the `migrator` instance.