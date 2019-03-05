You may wish create a process or pipeline to control your application. TeensyPHP provides the '''middleware' method, to
execute callables in order:

```php
middleware(callable ...$method)
```

example:

```php
```php
// index.php
route(method(GET), url_path("/"), middleware(sso(), function() {
    render(200, json_out(["hello" => "world"]));
}));

// route not found
render(404, json_out([]));
```
```