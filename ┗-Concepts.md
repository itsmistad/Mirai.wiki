# Concepts

In this section, you'll find examples of concepts implemented in the application's source code. Each section directly correlates with a question on the [Table of Contents](https://github.com/itsmistad/Mirai/wiki/Table-of-Contents). 

## 1. How do I access a service?

All service instances are stored in the RootService. Ensure you have a reference to the RootService passed into your class's constructor, then store a local reference to the service.

Below is a full example of a class `FakeService` using RootService to log something through LogService.
> **Accessing a service**
> ```js
> let log;
> class FakeService {
>   constructor(root) { // 1. Reference to the RootService gets passed in.
>     log = root.log; // 2. Local reference to the service gets stored.
>   }
>   logStuff() {
>     log.info('Log all the things!'); // 3. LogService.info() gets invoked.
>   }
> }
> module.exports = FakeService;
> ```

To access RootService within `src/app.js`, the example is slightly different:
> **Accessing a service (app.js)**
> ```js
> const RootService = require('./services/rootService');
> const root = new RootService();
> const log = root.log;
> class App {
>   static async Start() {
>     log.info('WRONGGG LEvveerr...~');
>   }
> }
> App.Start(); // Pull the lever, Kronk!
> ```

## 2. How do I create a service?

For an example of a service, refer to the first example [above](https://github.com/itsmistad/Mirai/wiki/%E2%94%97-Concepts#1-how-do-i-access-a-service).

Then, following the same example, add your service's instance to the RootService:

> **Adding to RootService**
> ```js
> const FakeService = require('./fakeService');
> class RootService {
>   constructor() {
>     this.fake = new FakeService(this);
>   }
> }
> module.exports = RootService;
> ```

## 3. How do I format a unit test case?

Below is an example of a unit test case for a fake service that simply checks for a proper export:

> ```js
> 'use strict';
>
> const chai = require('chai');
> const sinon = require('sinon');
> const sinonChai = require('sinon-chai');
> chai.should();
> chai.use(sinonChai);
> 
> const FakeService = require('../../../services/fakeService');
> const UnitTest = require('../unitTest');
> 
> describe('[UNIT] fakeService', function() {
>   before(function() {
>     UnitTest.Setup();
>   });
> 
>   it('should export service', function() {
>     FakeService.should.be.a('Function');
>   });
> 
>   describe('#funcName()', function() {
>     it('should do something', function() {
>     });
>   });
> });
> ```

## [UnitTest](https://github.com/itsmistad/Mirai/blob/develop/src/test/unit/unitTest.js)

All unit tests integrate a `UnitTest` base class that abstracts (1) root setup, (2) JSON configuration, (3) database configuration, and (4) log toggling. Below are the different functions that exist in `UnitTest`.

### `Setup()`

**Description**

> Creates the `RootService` instance and mocks the `ConfigService`. All other services need to be mocked within your test case.

**Example**

>```js
> before(function() {
>   UnitTest.Setup();
>   const root = UnitTest.Root; // Grabs the RootService instance
> });
>```

### `SetJsonConfig(config)`

**Description**

> Overrides the values within the `ConfigService` using the specified `config` object. This will not override the entire `ConfigService` JSON configuration.

**Example**

>```js
> before(function() {
>   UnitTest.Setup();
> });
> it('#funcName()', function() {
>   should('do something', function() {
>     UnitTest.SetJsonConfig({
>       log: {
>         debug: false
>       }
>     });
>   });
> });
>```

### `SetDbConfig(config)`

**Description**

>Retrieves the content of the specified `key` from the "mirai-app" S3 bucket.

**Example**

>```js
> before(function() {
>   UnitTest.Setup();
> });
> it('#funcName()', function() {
>   should('do something', function() {
>     UnitTest.SetDbConfig({
>       logging: {
>         level: {
>           key: 'Logging.Level'
>           value: 2
>         }
>       }
>     });
>   });
> });
>```

### `SetLoggingFlag(flag)`

**Description**

> Sets the flag handling whether logs should appear in the console while running tests.

**Example**

>```js
> before(function() {
>   UnitTest.Setup();
>   UnitTest.SetLoggingFlag(true);
> });
>```

## 4. How do I format an integration test case?

Below is an example of an integration test case for a fake service that actually calls a function and asserts on the input:

> ```js
> 'use strict';
>
> const chai = require('chai');
> chai.should();
> 
> const FakeService = require('../../../services/fakeService');
> const IntegrationTest = require('../integrationTest');
> 
> describe('[INTEGRATION] fakeService', function() {
>   before(function() {
>     IntegrationTest.Setup();
>   });
> 
>   describe('#funcName()', function() {
>     it('should do something', function() {
>       // Setup
>       IntegrationTest.SetJsonConfig({
>         application: {}
>       });
>       const fake = new FakeService(IntegrationTest.Root);
>
>       // Execute
>       var result = fake.verifyApplication(); // Verifies application is not null
>       
>       // Assert
>       result.should.not.be.null;
>       result.should.deep.equal({});
>     });
>   });
> });
> ```

## [IntegrationTest](https://github.com/itsmistad/Mirai/blob/develop/src/test/integration/integrationTest.js)

All integration tests integrate an `IntegrationTest` base class that abstracts (1) root setup, (2) JSON configuration, and (3) log toggling. This is essentially the same as the `UnitTest` class, however, this class will attach real instances of the `S3Persister`, `MongoDbPersister`, and `ConfigService` (although ConfigService's JSON configuration can be manipulated).

## 5. How do I create a new page (view + controller + stylesheet + client-side JS)?

This section is split into the 4 parts stated above.

1. [Create a "view" for the page](https://github.com/itsmistad/Mirai/tree/develop/src/views/).
2. [Create a "controller" for the page](https://github.com/itsmistad/Mirai/tree/develop/src/controllers/).
3. In `src/assets/scss/`, follow the same directory naming for steps 1 and 3 to add `<name>.scss`.
4. In `src/assets/js/`, follow the same directory naming to add `<name>.js`.
5. Add the following section to the bottom of your "view" file, replacing `path/name` as needed:
> ```html
> {{#yield-styles}}
>     <link rel='stylesheet' href='/css/path/name.css' />
> {{/yield-styles}}
>  
> {{#yield-scripts}}
>     <script type="text/javascript" src="/js/path/name.js"></script>
> {{/yield-scripts}}
> ```

## 6. How do I format my scss/css?

There are only two rules:
1. Don't override existing style classes.
2. Follow the naming convention for selectors, both ID and class:
> ```css
> #pagename__id-should-be-spaced-like-this {
> }
> .pagename__class-as-well {
> }
> ```

## 7. How do I manipulate an element/container using Mirai's shared classes?

Use any of the shared classes found [here ](https://github.com/itsmistad/Mirai/blob/develop/src/assets/scss/shared/theme.scss) (search for "Shared Classes") by adding them to your element's/container's `class=""` attribute in the "view" file.

## 8. How do I create/use partials?

Read the README at the bottom of [this page](https://github.com/itsmistad/Mirai/tree/develop/src/views/shared).

## 9. How do I create/use shared stylesheet variables?

Checkout [this file](https://github.com/itsmistad/Mirai/blob/develop/src/assets/scss/shared/vars.scss) for a list of Sass variables and [this file](https://github.com/itsmistad/Mirai/blob/develop/src/assets/scss/shared/util.scss) for a list of Sass functions and mix-ins. 

You can use variables by first importing the file and then referencing the variable:
> 1. `@import "shared/vars";`
> 2. `background-color: $color_background;`

For functions, it's fairly similar:
> 1. `@import "shared/util";`
> 2. `font-size: em(14px);`

You can use mix-ins like so:
> ```scss
> @include for-phone-only {
>     #home__example {
>         background-color: white;
>     }
> }
> ```

## 10. How do I use the shared device breakpoints?

First, read the example above on how to use mix-ins.
Next, here's a list of valid breakpoint mix-ins in `util.scss`:
> 1. `for-custom-down($custom)`
> 2. `for-custom-up($custom)`
> 3. `for-phone-only`
> 4. `for-small-tablet-up`
> 5. `for-small-tablet-down`
> 6. `for-large-tablet-up`
> 7. `for-large-tablet-down`
> 8. `for-laptop-up`
> 9. `for-laptop-down`
> 10. `for-desktop-up`
> 11. `for-desktop-down`
> 12. `for-ultrawide-only`

## 11. How do I use Mirai's client-side JS functions?

Because `theme.js` and `util.js` are imported at the layout level, all of Mirai's shared properties and functions are accessible to you in your view's JS script. Below, you will find an extensive list of these properties and functions.

### `<>.scroll(callback)`

**Description**

> Registers an "on-scroll" hook for the jQuery element that replaces `<>`. This will trigger the callback when the user scrolls on the page.

> Passes an event object to the callback with `position.top` and `position.bottom` as values.

**Example**

>```js
>   $('body').scroll(function(event) {
>     console.log(position.top);
>   });
>```

### `<>.resize(callback)`

**Description**

> Registers an "on-resize" hook for the jQuery element that replaces `<>`. This will trigger the callback when the window resizes.

> Passes an event object to the callback with `size.width` and `size.height` as values.

**Example**

>```js
>   $('body').resize(function(event) {
>     console.log(size.width);
>   });
>```

### `redirect(url)`

**Description**

> Smoothly transitions from the current page to the specified `url`.

**Example**

>```js
>   redirect('https://mirai.mistad.net/');
>```

### `toggleScrollBar($e)`

**Description**

> Toggles the scrollbar of the given jQuery element `$e`.

**Example**

>```js
>   redirect('https://mirai.mistad.net/');
>```

### `selector`

**Description**

> An object containing all of the ID selectors for all elements in the application.

### `layer`

**Description**

> An object containing all of the `z-index` layers throughout the application.

### `color`

**Description**

> An object containing all of the colors defined in the `vars.scss`.

### `font`

**Description**

> An object containing all of the fonts defined in the `vars.scss`.

### `transition`

**Description**

> An object containing all of the transitions defined in the `vars.scss`.

### `classes`

**Description**

> An object containing all of the classes defined in the `theme.scss`.

## 12. How do I create a migration script?

> 1. Navigate to `src/migrations/scripts/`.
> 2. Copy and paste `~epoch-id.js`.
> 3. Replace `epoch` with the [current epoch time](https://www.epochconverter.com/).
> 4. Replace `id` with the story number from your task on Trello.
> 5. Remove line 1 from within the migration.
> 6. Replace the description within the migration to something more meaningful.
> 7. Add code to your `up(m)` and `down(m)` functions.

The `up(m)` and `down(m)` functions are provided an argument `m` -- this is the migrator instance. Using this argument, you can access the following properties and functions:
> 1. `m.log` - LogService
> 1. `m.env` - EnvironmentService
> 1. `m.get()` - MongoDbPersister.get()
> 1. `m.save()` - MongoDbPersister.save()
> 1. `m.update()` - MongoDbPersister.update()
> 1. `m.updateMany()` - MongoDbPersister.updateMany()
> 1. `m.replace()` - MongoDbPersister.replace()
> 1. `m.find()` - MongoDbPersister.find()
> 1. `m.findMany()` - MongoDbPersister.findMany()
> 1. `m.delete()` - MongoDbPersister.delete()
> 1. `m.deleteMany()` - MongoDbPersister.deleteMany()