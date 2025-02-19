TeensyPHP provides with an `TeensyPHPException` class that you can use to throw errors in your application.

```ph
use TeensyPHP\Exceptions\TeensyPHPException;
thow new TeensyPHPException("Error message", 500);
throw TeensyPHPException::throwNotFound();
throw TeensyPHPException::throwBadRequest();
throw TeensyPHPException::throwUnauthorized();
```

By default, when no arguments are provided, the error message is "Internal Server Error" and the status code is 500.

