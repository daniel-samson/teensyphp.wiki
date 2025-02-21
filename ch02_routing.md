TeensyPHP provides a very lightweight and simple router to manage the endpoints of your application. You can specify the endpoints using the _route_ function, which accepts two predicates and a callback function.  

```php
route(bool $method, bool $path, callable|string $action)
```

if you need to group your url paths together, TeensyPHP also provides the _routerGroup_ function.


```php
routerGroup(string $pathPrefix, callable $action)
```
 

### HTTP Verb/Method filtering

TeensyPHP provides the _method_ predicate to assist you in filtering the HTTP method
from the client request.

```php
method(string $method)
```

You can choose to use the pre-defined constants:
```php
method(GET);
method(POST);
method(PUT);
method(PATCH);
method(DELETE);
method(HEAD);
method(CONNECT);
method(OPTIONS);
method(TRACE);
```

### URL filtering

TeensyPHP provides the _url_path_ predicate for simple urls:

```php
url_path("/contact-us")
```

and _url_path_params_ for urls with parameters:

```php
url_path_params('/orders/from/:from_date/to/:to_date')
```

the parameters follow the **/:param_name** pattern, which you can access via the
**$_GET** super global.

```php
$from_date = $_GET[':from_date'];
$to_date = $_GET[':to_date'];
```

### Single Action Functions

TeensyPHP has the concept of callable actions to handle the endpoints of your application:

```php
route(method(GET), url_path('/contact-us'), function() {
    // do something
});
```

or for url `/api/info` using a routerGroup:

```php
routerGroup("/api" function() {
  route(method(GET), url_path('/info'), function() {
    // do something
  });
});
```

### Single Action Controller
TeensyPHP has the concept of single action controllers to handle the endpoints of your application:
```php
class ListPosts
{
    public function __invoke()
    {
        render(200, json_out(["message" => "hello world"]);
    }
}
```

You can then pass the class name into the route function:

```php
route(method(GET), url_path('/contact-us'), ListPosts::class);
```

