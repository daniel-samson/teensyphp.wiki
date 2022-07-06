TeensyPHP provides the stop() method when you wish to exist the process early.

```php
stop(int $code = 0)
```

### Example
```php
<?php

function Authentication() {
    // prevent process from going further:
    stop(1)
} 
```

You should stop() instead of exit(), as it will enable you to write tests, that capture the the output of controller actions.

## Testing


```php
<?php

use PHPUnit\Framework\TestCase;


class RouterTest extends TestCase
{
    public function test_action()
    {
        router(function () {
           route(method(GET), '/', function() {
               json_out(['data' => 'foo']);
           })
        });
        $this->expectOutputString('{"data":"foo"}');
        $this->assertEquals(500, http_response_code());
    }

}
```