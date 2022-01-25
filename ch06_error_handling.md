The TeensyPHP `router()` function contains an error handler. Simple throw an exception or error with the corresponding code eg:

```php
throw new \Error("Something went wrong", 500);
```

TeensyPHP in this case will output the following error with a status code of 500:
```json
{
  "error": "Something went wrong"
}
```