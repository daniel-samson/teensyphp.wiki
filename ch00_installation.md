### Create a new project
```bash
mkdir new-project
cd new-project
composer init
```


### Get teensyphp
```bash
composer require daniel-samson/teensyphp
``` 

### Create index.php
```php
<?php
require_once __DIR__ . '/vendor/autoload.php';
ini_set('display_errors', 'Off');
error_reporting(E_ALL);

try {
    // home / landing page
    route(method(GET), url_path("/"), function () {
        render(200, json_out(['status' => 'up']));
    });

    // Add your endpoints / routes here ...

    // route not found
    render(404, json_out(['error' => 'not found']));
} catch (Exception $e) {
    error_log($e->getMessage());
    error_log($e->getTraceAsString());
    render($e->getCode(), json_out(['error' => $e->getMessage()]));
} catch (Error $e) {
    error_log($e->getMessage());
    error_log($e->getTraceAsString());
    render($e->getCode(), json_out(['error' => $e->getMessage()]));
}
```

