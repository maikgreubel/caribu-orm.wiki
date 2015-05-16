# Annotations

Annotations are an elegant way to remove programatic or file-based configuration and store the interface meta information directly in code. Caribu provides a number of these annotations to control non-standard behaviour or extended functionality which would need a coding approach to implement the feature.

First some basic annotations to modify default behaviour.

Let's assume, you have that Book class from [[entities|2---Use-entities]]. But you must not design a new database layout, because there exists already some book library master database. This database was designed by another person, which wrote the original book library software. You have the order to write a web-based application to replace the current one. The names of tables and columns follows non-standard design patterns, which you want to correct. But you are not allowed to change them in database because the current software must be functional during test-phase.

You can name your properties and class names following standard-rules and annotate them to use the existing names in database. Here a small example:

```php
/**
 * @table library_books
 */
class Book extends AbstractModel
{
  /**
   * @column pk_books;
   */
  private $id;

  /**
   * @column books_name
   */
  private $name;

  /**
   * @column books_short_description
   */
  private $summary;

  //... getters and setters
}
```

Caribu analyzes the doc comments scope of classes and properties to modify standard behaviour about naming. So you can provide a clean code web-app which uses the old database design. All parties are happy. :-)

So let's go on to [[further annotation features|4---Entity-relations]]