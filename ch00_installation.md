## Creating a new project

### Install teensyphp command line tool
```shell
composer global require daniel-samson/teensyphp
```

### Update TeensyPHP CLI

```shell
composer global update
```

### Create a new project

```shell
teensyphp new project-name
```


## Begin

```shell
cd project-name
composer install
```

### Configure database

Edit `.env` file
### Start buit in web server

```shell
composer dev
```

- open web route [http://localhost:8000](http://localhost:8000)
- open api route [http://localhost:8000/api](http://localhost:8000/api)

## Add to an existing project

### teensyphp package
```shell
composer require daniel-samson/teensyphp
```


### Update your entry point file

If you want to use TeensyPHPs routing capability, then you should add the router to your entry point file.

```php
// index.php
router(function() {
     route(method(GET), "/", function() {
         json_out(["hello" => "world"]);
     });
    // add your routes here
});



