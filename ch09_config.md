
The config class is used to get configuration values from the environment variables. 

```php
Config::get('DATABASE_ENGINE', 'sqlite');
```


You can also create a `.env` file during development.

```ini
# mysql / pgsql / sqlsrv
#DATABASE_ENGINE=mysql
#DATABASE_DATABASE=teensyblog
#DATABASE_USERNAME=teensyblog
#DATABASE_PASSWORD=secret
#DATABASE_HOST=127.0.0.1
#DATABASE_PORT=3306

# sqlite
#DATABASE_ENGINE=sqlite
#DATABASE_DATABASE=teensyblog.sqlite
```

Then in your entry point file, load the `.env` file:

```php
Config::loadEnvFile(APP_ROOT );
```
