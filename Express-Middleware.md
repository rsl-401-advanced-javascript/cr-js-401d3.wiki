# Creating your own middleware function

A middleware is just a function ran when a request is made to the applicable route(s) and before the request hits the endpoint.

## For all routes
```
app.use(function(req, res, next) {
  console.log('Request made at ' + Date.now());
  next();
});
```

## For a specific route

```
app.use('/things', function(req, res, next) {
  console.log('Request made at ' + Date.now());
  next();
});
```