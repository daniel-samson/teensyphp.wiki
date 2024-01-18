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

router(function() {
    // uncomment when using laravel valet:
    // use_request_uri();
    // health check
    route(method(GET), url_path("/"), function () {
        render(200, json_out(['status' => 'up']));
    });

    // Add your endpoints / routes here ...
});
```

