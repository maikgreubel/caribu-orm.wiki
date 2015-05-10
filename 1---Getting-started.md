# Getting started

## Adding dependency

First you need to get the ORM as dependency into your project. The preferred way is to use a composer.json file and add it to "require" section:

```javascript
{
  "require" : {
    "nkey/caribu": "dev-master"
  }
}
```

## Configuration of runtime parameters

Caribu needs to be configured with a small amount of parameters. You have to provide the type of database and depending on type various additional parameters. Here is a list of examples how to configure it to use Sqlite or MySQL:

```php
// To configure the orm for Sqlite in-memory usage:

Orm::configure(array(
  'type' => 'sqlite',
  'file' => ':memory:'
));

// or to use a file
Orm::configure(array(
  'type' => 'sqlite',
  'file' => '/path/to/your/sqlite.db'
));
```

And the MySQL configuration parameters:

```php
Orm::configure(array(
  'type'     => 'mysql',
  'host'     => 'localhost',
  'schema'   => 'test',
  'user'     => 'test',
  'password' => 'test1234'
));
```

Now your project is ready to use the Orm. You can read on [[use entities|2---Use-entities]] to get knowledge about the usage of orm functionality.