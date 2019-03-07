Teensyphp also provides the template method to allow to use php files as templates, components, or mix-ins.

```php
template(string $path, array $variables)
```

### Example
Template
```php
//homepage.php
<h1>Welcome Home <?php echo $username ?></h1>
```

Router
```php
// index.php
route(method(GET), url_path("/"), function() {
    render(200, html_out(template('homepage.php', ['username' => $_SESSION['username']));
});

// route not found
render(404, json_out([]));
```
