Before reading any further, please be sure you've read all of the [README](https://github.com/itsmistad/Mirai/tree/develop/src/migrations).

## [Migrator](https://github.com/itsmistad/Mirai/blob/develop/src/migrations/migrator.js)

**Description**

The `migrator` is not like traditional services in the application. It is not accessed by any point in the codebase other than from migration scripts (which are also not accessed by any point in the codebase other than from the `migrator`). The `migrator` instance is accessible from each script's `up` and `down` functions. Within [this instance](https://github.com/itsmistad/Mirai/blob/342487e06958084ae48f8add93fcfa92f5a99550/src/migrations/migrator.js#L16) is the log instance and the abstractions of all the `mongoDbPersister` functions.

### `async function runMigrations(currentTimestamp, timestampId)`

**Description**

>1. Checks if the user has specified a target (epoch) timestamp. If none is specified, all scripts will migrate upward (if possible).
>2. Scans the `/src/migrations/scripts/` directory for scripts that match the naming convention.
>3. Separates all scripts into "should migrate up" and "should migrate down" categories based on (1) the target timestamp, (2) the current timestamp saved in the database, and (3) the timestamp of the script.
>4. Sorts these two categories in chronological and reverse-chronological order, respectively.
>5. Executes all upward migrations in order from the current timestamp up to the target timestamp.
>6. Executes all downward migrations in order from the current timestamp down to the target timestamp.

***

## [Migration Scripts](https://github.com/itsmistad/Mirai/blob/develop/src/migrations/scripts/~id-epoch.js)

**Description**

A migration script is a type of script the `migrator` service looks for in order to execute database modifications. Migration scripts are a way of versioning database changes in a programmatic way. Through versioning, the `migrator` is able to rollback, execute, or skip scripts based on their epoch timestamps. For more information on naming your migration script, please refer back to the [README](https://github.com/itsmistad/Mirai/tree/develop/src/migrations).

**Example**

[See Implementation](https://github.com/itsmistad/Mirai/blob/develop/src/migrations/scripts/22-1581468790.js)

***

### `this.up = async function(m)`

The function the migrator calls when migrating past the current database version. `m` is the `migrator` instance.

### `this.down = async function(m)`

The function the migrator calls when migrating backwards from the current database version. `m` is the `migrator` instance.