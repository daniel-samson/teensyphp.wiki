You may need create a process or pipeline to control your application. TeensyPHP provides the '''middleware' method, to execute callables in order:

```php
middleware(callable ...$method)
```

### Authorisation Example
Let's say you want to create an API that requires Authorization header. We first need to create a middleware function that returns a callable.

```php
// authorization.php
function authorization(): callable {
    return function() {
        if(empty(header('authorization')) {
            render(403, json_out([]));
            exit(); // prevent the pipeline from continuing
        }
        // TODO: decode the header
    };
}
```
Now we reuse the authorisation check for our routes with the middleware function
```php
// index.php
route(method(GET), url_path("/"), middleware(authorization(), function() {
    render(200, json_out(["hello" => "world"]));
}));

// route not found
render(404, json_out([]));
```