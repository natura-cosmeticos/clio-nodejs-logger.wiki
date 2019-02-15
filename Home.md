- [General concepts](#general-concepts)
- [Giving an execution context to your logger](#giving-an-execution-context-to-your-logger)
- [Enabling log](#enabling-log)
  - [During development](#during-development)
  - [For production](#for-production)
- [Recipes](#recipes)
  - [API log](#api-log)
  - [Database log](#database-log)
  - [Creating a child logger](#creating-a-child-logger)

### General concepts

A good log is fundamental for troubleshooting and `clio-nodejs-logger` exists to solve commons needs that we had.

One good practice is have a standard schema. So we defined some basic attributes that exist in the logger context, so we don't need to pass in each `.log` call:

* name: it's value comes from the enviromnent variable `APP_NAME`
* timestamp: it's generate but the logger itself
* message: defined by the developer during the logger invocation, eg: `Logger.current().info('my message')`
* level: also it's defined by the developer during the logger invocation
* namespace: it's based on the namespace you defined in the constructor
* uptime: the current app uptime in seconds (comes from `os.uptime`)

Those are the basic attributes that Clio is aware by default, but you can also add custom attributes as shown in the example below:

```js
const Logger = require('../index');

const correlationId = '39c74d4d-50a9-4ccb-8c7d-ac413564f4a1';

const logger = new Logger({ context: { correlationId }, logPatterns: '*', namespace: 'app' });

const customAttributes = {
  currentUser: 'User X',
  orderNumber: '1234',
  orderStatus: 'PENDING',
};

logger.log('hello from Clio', customAttributes);
```

In the example above it's important to notice two lifecycle momments:

* Logger creation: during the creation we can setup your custom attributes like (correlationId, sessionId, etc), those values are outputted every time a log event occurs
* Logger event: this is when you call a `log` event, where you can pass the message and also as a second parameter custom attributes that will be outputted only in this log event

### Giving an execution context to your logger

The main motivation for us to build Clio library was solve the following problem: we don't have an execution Context

But what we mean by "execution Context" you could be asking... We needed to have attributes like [correlation id](https://www.enterpriseintegrationpatterns.com/patterns/messaging/CorrelationIdentifier.html), but we didn't to spread it across our application layers. That's why Clio was created.

Execution Context is not something well solved in JavaScript, and during our research process we found to solutions:

* Zone.js: https://github.com/angular/zone.js
* Domain: https://nodejs.org/api/domain.html

Even Domain is being a pending deprecation module, we choose it over Zone.js because it comes with Node.js.

So after a little of history let's see how we can create an execution context:

```js
const domain = require('domain');
const Logger = require('../index');

const currentDomain = domain.create();
const context = { correlationId: '39c74d4d-50a9-4ccb-8c7d-ac413564f4a1' };

currentDomain.logger = new Logger({ context, logPatterns: '*' });

function myAwesomeAppEntryPoint() {
  Logger.current().log('Awesome app running with execution context!');

  new Logger({ logPatterns: '*' }).log('Awesome app running without execution context!');
}

currentDomain.run(myAwesomeAppEntryPoint);
```

### Enabling log

But default log is not outputted, we need to configure the `logLevel` attribute to enable output. The configuration is baed on (debug)[https://www.npmjs.com/package/debug] and it's by namespace not by level. You need to configure the `logLevel` passing it in the Logger constructor but it's also possible via the enviromnent variable `LOG_NAMESPACES`.

#### During development

We recommend you to enable all log namespaces (`LOG_NAMESPACES: '*'`) and enable also pretty print (`LOGS_PRETTY_PRINT: '1'`).

#### For production

In production we the recommendation is disable the pretty print (by default is disabled) and configure `LOG_NAMESPACES` based on you need. We added some examples of valid configurations:

* LOG_NAMESPACES: '*' - it's going to log everything
* LOG_NAMESPACES: '' - it's going to disable the log
* LOG_NAMESPACES: 'http' - it's going to print only log events with namespace equals `http`
* LOG_NAMESPACES: 'db, integration' - `db` and `integration` namespaces will be outputted
* LOG_NAMESPACES: '*,-db' - it's going to log everthing, except log events with `db` namespace
* LOG_NAMESPACES: 'http:*,-http:routes' - it's to print every log with `http` namespace, except with the namespace `http:routes`

### Recipes

#### API log

In this recipe we are going to showcase an Express app using Clio.

**Source code:** https://github.com/natura-cosmeticos/clio-nodejs-logger/tree/master/samples/express-api

To add Clio do an Express app you will need:

1. Create a middleware to setup Clio, in our example we created [`clio-middleware.js`](https://github.com/natura-cosmeticos/clio-nodejs-logger/blob/master/samples/express-api/clio-middleware.js)

   * in `requestContext` we are getting some context attributes which origin is header from request
   * in `createLogger` is possible to enable a "debug mode", where our application will log everything
   * finally in `contextMiddleware` we are using `domain` to create an execution context and also we setup `res.locals.logger` that is a new Logger instance with the `http` namespace
2. Create a middleware ([`logging-middleware`](https://github.com/natura-cosmeticos/clio-nodejs-logger/blob/master/samples/express-api/logging-middleware.js)) to log all input and output from our API


#### Database log

Pending

#### Creating a child logger

Pending

