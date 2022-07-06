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
