*Note: This applies to any Express middleware, not just Helmet ones.*

Helmet users often want to set a header conditionally. These desires vary but usually fall into two groups:

1. Per request, I want to skip some middleware conditionally.
1. Per request, I want to use some middleware with different options.

# I want to conditionally skip some middleware

To skip some middleware conditionally, create your own middleware function that conditionally calls the middleware function at hand.

For example, you could decide to conditionally enable a Content Security Policy for a subset of users. Here's how that could look:

```js
const cspMiddleware = helmet.contentSecurityPolicy({ /* ... */ });

app.use((req, res, next) => {
  if (req.user.isContentSecurityPolicyEnabled) {
    cspMiddleware(req, res, next);
  } else {
    next();
  }
});
```

# I want to use some middleware with different options

To change a middleware's options per request, re-initialize the middleware for each request.

For example, you may wish to use a nonce value in your Content Security Policy, which changes every time. Here's how that might look:

```js
const crypto = require("crypto");

// ...

app.use((req, res, next) => {
  res.locals.cspNonce = crypto.randomBytes(16).toString("hex");

  const cspMiddleware = helmet.contentSecurityPolicy({
    directives: {
      // ...
      scriptSrc: ["'self'", `'nonce-${res.locals.cspNonce }'`],
    },
  });
  cspMiddleware(res, res, next);
});
```