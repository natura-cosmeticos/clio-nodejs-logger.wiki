- [General concepts](#general-concepts)
- [Recipes](#recipes)
  - [API log](#api-log)
  - [Database log](#database-log)
  - [Custom log](#custom-log)
  - [Enabling log](#enabling-log)

### General concepts

A good log is fundamental to any troubleshooting and `clio-nodejs-logger` exists to solve commons needs that we had.

One of the practices to have a good log is have a standard schema, so we defined some basic attributes that exist in the logger context, so we don't need to pass in each `.log` call:

* service: it's value comes from the enviromnent variable `APP_NAME`
* timestamp: it's generate but the logger itself
* message: defined by the developer during the logger invocation, eg: `Logger.current().info('my message')`
* level: also it's defined by the developer during the logger invocation
* correlationId: it's comes from the header and it's add to the `Logger.current` by the express middleware
* requestId: this can comes from the header and if it's not defined, it is going be generated with a UUID value
* sessionId: more one attributes that is based on the header value, but it's possible to set programmatically, eg: `Logger.current().setSessionId(MY_SESSION_ID);`
* customerId: based on the header received

Those are the basic attributes that Clio is aware by default, but you can also add custom attributes as showed in the example below:

```js
const logRequestAttributes = Object.freeze([
  'baseUrl',
  'body',
  'method',
  'params',
  'protocol',
  'query',
  'upgrade',
]);

function commonAttributes(req) {
  return {
    fullUrl: `${req.protocol}://${req.headers.host}${req.originalUrl}`,
    headers: req.rawHeaders,
    host: req.headers.host,
    url: req.originalUrl,
  };
}

logger.log(`Starting ${req.method} on ${req.path}`, {
    ..._.pick(req, logRequestAttributes),
    ...commonAttributes(req),
  })
```

### Recipes

#### API log

#### Database log

#### Custom log

#### Enabling log
