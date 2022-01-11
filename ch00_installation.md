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
    // home / landing page
    route(method(GET), url_path("/"), function () {
        render(200, json_out(['status' => 'up']));
    });

    // Add your endpoints / routes here ...

    // route not found
   throw new \Error('Not Found', 404);
});
```

