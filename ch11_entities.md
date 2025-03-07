With the Crud trait, Teensy PHP provides common database functions for all entities. it is recommended to extend the BaseEntity class to share the database connection, ArrayAccessImplementation, Crud across all entities.

```php
use TeensyPHP\Traits\Crud;
use TeensyPHP\Traits\ArrayAccessImplementation;

class BaseEntity
{
    use ArrayAccessImplementation, Crud;
}
```

in your entry point file, you need to set the database connection:

```php
BaseEntity::$DB = Database::connect(
    Config::get("DATABASE_ENGINE", "sqlite"),
    Config::get("DATABASE_DATABASE", "teensy.sqlite"),
    Config::get("DATABASE_HOST"),
    Config::get("DATABASE_PORT"),
    Config::get("DATABASE_USERNAME"),
    Config::get("DATABASE_PASSWORD"),
)->connection();
````

then you can create your entities like this:
```php
class User extends BaseEntity
{
    public static string $table = 'users';
    public int $id;
    public string $name;
}
```

### Making Entities

Make allows you to create a entity from an array of fields. 

```php
$userFromRequest = User::make($_POST);
```

> Make sure that you add each required column in the database, as a property of the entity.

### Reading or listing

```php
$user = User::find(1);
$users = User::findAll();
```


### Creating a new record

```php
$user = User::create([
    'name' => 'John Doe',
    'email' => 'john@doe.com',
]);
```

### Updating an existing record

```php
$user = User::update([
    'name' => 'Jane Doe',
    'email' => 'jane@doe.com',
], 1);
```

### Deleting

```php
User::delete(1);
```

## Array access
Teensy PHP provides array access implementation trait for all entities. This also includes the `toArray()` method.
