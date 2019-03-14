TeensyPHP also provides the template method to allow to use php files as templates, components, or mix-ins.

```php
template(string $path, array $variables)
```

### Example Template
```php
//homepage.php
<h1>Welcome Home <?= $username ?></h1>
```

**Use template in the  router**
```php
// index.php
route(method(GET), url_path("/"), function() {
    render(200, html_out(template('homepage.php', ['username' => $_SESSION['username']));
});

// route not found
render(404, json_out([]));
```
### Components / Mixins
Sometimes it might make sense to make some smaller templates so that you can reuse them in multiple templates. We can simply reuse the _template_ function to achieve this.

Let's create a component to keep all the css imports:
```php
// components/css.php
<link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css" integrity="sha384-ggOyR0iXCbMQv3Xipma34MD+dH/1fQ784/j6cY/iJTQUOhcWr7x9JvoRxT2MZw1T" crossorigin="anonymous">
```

Now we can create a component for the head of all pages, so that do not need to edit the head in each page template:
```php
// components/page_header.php
<!DOCTYPE html>
<html>
<head>
<title>My site - <?= $title ?></title>
<?= template(__DIR__.'/components/css.php', [] ?>
</head>
<body>
```

Just to keep things sane, lets also add a footer as well:
```php
// components/page_footer.php
</body>
</html>
```
Now we can create our main templates with less mark up and we can ensure that we only need to edit the head tag once:
```php
// homepage.php
<?= template(__DIR__.'/components/page_header.php', ['title' => 'Welcome Home']) ?>
<h1>Hello World</h1>
<?= template(__DIR__.'/components/page_footer.php', []) ?>
```

We can use the _template_  function in the router:
```php
route(method(GET), url_path("/"), function() {
    render(200, html_out(template('homepage.php', []));
});
```
### Templating other file types
The template function is not just limited to html. The file type is controlled by the content function (see [controlling actions](ch03_controlling_actions) for details)

Lets create a template for json errors
```php
<?php // components/json_error.php ?>
{
  "errors": {
    "code": <?= json_encode($code) ?>,
    "title": <?= json_encode($message) ?>
  }
}
```

Now we render them when an exception is thrown:
```php
try {
    // something
} catch (Exception $e) {
    render(500, content(JSON_CONTENT, template(__DIR__.'/components/json_error.php', ['code' => $e->getCode(), 'message' => $e->getMessage()]));
}
```