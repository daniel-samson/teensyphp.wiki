Teensy PHP offers some basic functions to control your application.

You may need to control your application based on a header such as the _Accept_ header:
```php
$header = request_header(string $header)
```

When creating a API you may wish to get JSON posted in the body of the request:

```php
$body = json_in()
```

To send a response to the client you can render an output:
```php
render(int $http_code, string $content): void
```


To control the content type of the content:
```php
content(string $type, string $content): string
```

When creating an API you may need to output JSON content:
```php
json_out(array $array): string
```
To respond with HTML content:
```php
html_out(string $content): string
```

To redirect the client to an other url:

```php
redirect(string $url)
```

### Router Example
```php
// index.php
route(method(GET), url_path("/"), function() {
    render(200, json_out(["hello" => "world"]));
});

route(method(GET), url_path("/contact-us"), function() {
    render(200, html_out(template(__DIR__."/template/contact-us.php", [])));
});

route(method(GET), url_path("/site.css"), function() {
    render(200, content(CSS_CONTENT, file_get_contents(__DIR__.'/assets/site.css')));
});

// route not found
render(404, json_out([]));
```

TeensyPHP also provides the following pre defined constants for the content type:

```php
content(ATOM_CONTENT, $content);
content(CSS_CONTENT, $content);
content(JAVASCRIPT_CONTENT, $content);
content(JSON_CONTENT, $content);
content(PDF_CONTENT, $content);
content(TEXT_CONTENT, $content);
content(HTML_CONTENT, $content);
content(XML_CONTENT, $content);
```