# Use entities

The ORM makes use of entities which must be successors of the AbstractModel class. Here a basic example. Let's say we have a book store and need to persist all books in database for easy finding. Your database table has been created with this ddl sql statement:

```sql
CREATE TABLE book (id INTEGER PRIMARY KEY, name VARCHAR(250), summary TEXT);
```

For every column you add a class property named identically to column name and provide a getter as well as setter function in camel-case pattern.

```php
/*** application/Book.php ***/

class Book extends \Nkey\Caribu\Model\AbstractModel
{
  private $id;

  private $name;

  private $summary;

  public function getId()
  {
    return $this->id;
  }

  public function setId($id)
  {
    $this->id = $id;
    return $this;
  }

  public function getName()
  {
    return $this->name;
  }

  public function setName($name)
  {
    $this->name = $name;
    return $this;
  }

  public function getSummary()
  {
    return $this->summary;
  }

  public function setSummary($summary)
  {
    $this->summary = $summary;
    return $this;
  }
}
```

Now you are ready to add new books by creating a instance of Book and persist them into database:

```php
/*** index.php ***/

/** ... here orm runtime configuration **/

$book = new Book();
$book->setName('A brief history of time');
$book->setSummary('From wikipedia: A Brief History of Time: From the Big Bang to Black Holes is a 1988 popular-science book by British physicist Stephen Hawking.[1] It became a bestseller and sold more than 10 million copies in 20 years.[2] It was also on the London Sunday Times bestseller list for more than four years and was translated into 35 languages by 2001.[3]');

$book->persist();
```

That's all folks! (No, just kidding) Read more about [[annotations|3---Annotations]].