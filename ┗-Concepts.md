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

## 3. How do I format an integration test case?