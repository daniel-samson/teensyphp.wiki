Teensy PHP offers some basic functions to control your application.

You may wish to control your application based on a header such as Accept:
```php
$header = request_header(string $header)
```

You may wish to accept json as the content type

```php
$body = json_in()
```

You will likely need a means to send a response:
```php
render(int $http_code, string $content): void
```


You may need to control the content type:
```php
content(string $type, string $content): string
```

You may wish to respond with json:
```php
json_out(array $array): string
```

You may wish to respond with html:
```php
html_out(string $content): string
```

You may wish to redirect the client to an other url:

```php
redirect(string $url)
```

### Example
```php
// index.php
route(method(GET), url_path("/"), function() {
    render(200, json_out(["hello" => "world"]));
});

route(method(GET), url_path("/contact-us"), function() {
    render(200, content(HTML_CONTENT, template(__DIR__."/template/contact-us.php")));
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