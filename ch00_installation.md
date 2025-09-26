## Creating a new project

### Install teensyphp command line tool
```shell
composer global require daniel-samson/teensyphp
```

### Update Teensyphp

```shell
composer global update

### Create a new project

```shell
teensyphp new project-name
```


## Begin

```shell
cd project-name
cp .env.example .env
```

### configure database

Edit `.env` file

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


