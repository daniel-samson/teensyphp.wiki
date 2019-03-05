# Teensy PHP

The minimalists web framework

## Features
- Strongly typed
- Avoids object oriented programming encapsulation
- Favor arrays and functions over objects
- Favor vanilla php over a library
- Easy to inject or replace functionality

## Example
```php
// index.php
route(method(GET), url_path("/"), function() {
    render(200, json_out(["hello" => "world"]));
});

// route not found
render(404, json_out([]));
```