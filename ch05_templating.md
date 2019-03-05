Teensyphp also provides a very lightweight templating which uses the existing
php syntax.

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
    render(200,content(PLAIN_CONTENT, template('homepage.php', ['username' => $_SESSION['username']));
});

// route not found
render(404, json_out([]));
```
