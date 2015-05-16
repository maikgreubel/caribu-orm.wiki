In many application exists entities, which have relations to other entities. Let's say, the books have a relation to authors. Books and author entities are stored in different tables. Because it is a many-to-one relation in point of view from books to authors, we don't need a further table to connect the entities. We will just store the primary key of author in table of books as foreign key constraint. So we have these statements to create tables (e.g. for Sqlite):

```sql
CREATE TABLE authors (id INTEGER PRIMARY KEY, name TEXT);
CREATE TABLE books (id INTEGER PRIMARY KEY, name TEXT, summary TEXT, authorid INTEGER, FOREIGN KEY(authorid) REFERENCES authors(id));
```

Then we have two entity classes which have relations:

```php
/**
 * @entity
 * @table authors
 */
class Author extends AbstractModel
{
  /**
   * @id
   * @var int
   * @column id
   */
  private $id;

  /**
   * @column name
   * @var string
   */
  private $name;

  /**
   * @return int
   */
  public function getId()
  {
    return $this->id;
  } 

  /** ... all other setters and getters ... **/
}
```

And book entity:

```php
/**
 * @entity
 * @table books
 * @cascade
 */
class Book extends AbstractModel
{
  /**
   * @id
   * @column id
   * @var int
   */
  private $id;

  /**
   * @column name
   * @var string
   */
  private $name;

  /**
   * @column summary
   * @var string
   */
  private $summary;

  /**
   * @column authorid
   * @var Author
   */
  private $author;

  /**
   * @param int $id
   */
  public function setId($id)
  {
    $this->id = $id;
    return $this;
  }

  /**
   * @return int
   */
  public function getId()
  {
    return $this->id;
  }

  /** ... setters and getters for $name and $summary ... **/

  /**
   * @param Author $author
   */
  public function setAuthor(Author $author)
  {
    $this->author = $author;
    return $this;
  }

  /**
   * @return Author
   */
  public function getAuthor()
  {
    return $this->author;
  }
}
```

Then we just create an author (or read some existing from database) and set it as referenced entity into the book entity:

```php
$author = new Author();
$author->setName('Steven Hawking');

$book = new Book();
$book->setName('A brief history of time')
  ->setSummary('From wikipedia: From the Big Bang to Black Holes is a 1988 popular-science book')
  ->setAuthor($author);

$book->persist();
```

Because of the annotations Caribu knows how and where to store the information in database. You don't need to write SQL statements or functions which execute them, because the orm already has that functionality.

It is also possible to store information which have [[many-to-many relations|5---Many-to-many-relations]], but that will be handled in another article.