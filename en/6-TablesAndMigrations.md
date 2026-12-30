# Creating Tables and Migrations

- [Creating a Table](#creating-a-table)
- [Column Operations](#column-operations)
- [Using Migrations](#using-migrations)

## Creating a Table <a name="creating-a-table"></a>

```php
DBForge::createTable('products',
[
    'id'    => [DB::int(11), DB::primaryKey(), DB::autoIncrement()],
    'name'  => [DB::varchar(255), DB::notNull()],
    'price' => [DB::float()],
    'stock' => [DB::int(11), 'DEFAULT 0']
]);
```

```php
DBForge::renameTable('products', 'items');   # renames it
DBForge::truncate('products');               # empties it
DBForge::dropTable('products');              # deletes the table
```

## Column Operations <a name="column-operations"></a>

```php
DBForge::addColumn('products', ['barcode' => [DB::varchar(50)]]);
DBForge::modifyColumn('products', ['barcode' => [DB::varchar(100)]]);
DBForge::renameColumn('products', ['barcode code' => [DB::varchar(100)]]);
DBForge::dropColumn('products', 'code');
```

To see the columns of a table:

```php
output( DB::get('products')->columns() );
```

## Using Migrations <a name="using-migrations"></a>

A migration keeps a table change in a file. When you move the project to another computer, you can create the tables again with a single command.

**1. Create the file:**

```shell
php zerocore create-migration Notes
```

**2. Fill in `up()` and `down()` in the new file:**

`Projects/Frontend/Models/Migrations/Notes.php`

```php
public function up()
{
    return $this->createTable
    ([
        'id'   => [DB::int(11), DB::primaryKey(), DB::autoIncrement()],
        'text' => [DB::varchar(255)]
    ]);
}

public function down()
{
    return $this->dropTable();
}
```

**3. Run it:**

```shell
php zerocore up-migration Notes
```

To undo it:

```shell
php zerocore down-migration Notes
```

More details (in Turkish): [Forge](https://docs.znframework.com/database-usage/veritabani-bicimlendirme-kutuphanesi), [Migrations](https://docs.znframework.com/database-usage/gocler), [Data Types](https://docs.znframework.com/database-usage/veritabani-veri-turleri)
