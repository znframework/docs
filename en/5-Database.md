# Database: List, Insert, Update, Delete

- [Connection](#connection)
- [Getting Records](#getting-records)
- [Writing Conditions](#writing-conditions)
- [Insert, Update, Delete](#insert-update-delete)
- [Joining Tables](#joining-tables)
- [Example: Product List With Pagination](#example-product-list-with-pagination)
- [Seeing the Query](#seeing-the-query)

## Connection <a name="connection"></a>

In `Projects/Frontend/Config/Database.php`:

```php
'database' =>
[
    'driver'   => 'mysqli',
    'host'     => 'localhost',
    'database' => 'database_name',
    'user'     => 'username',
    'password' => 'password',
```

You do not need to change the rest of the file.

## Getting Records <a name="getting-records"></a>

```php
$products = DB::get('products')->result();                          # all records
$product  = DB::where('id', 5)->get('products')->row();             # single record
$count    = DB::get('products')->totalRows();                       # number of records
$names    = DB::select('id', 'name')->get('products')->result();    # selected columns
$last     = DB::orderBy('id', 'desc')->limit(5)->get('products')->result();

echo $product->name;
```

You can also write `DB::products()` instead of `DB::get('products')`.

## Writing Conditions <a name="writing-conditions"></a>

```php
DB::where('price >', 100)->get('products');                           # greater than
DB::where('price >', 100)->where('stock', 0)->get('products');        # and
DB::where('stock', 0, 'or')->where('price <', 10)->get('products');   # or
DB::whereLike('name', 'pen')->get('products');                        # contains
DB::whereIn('id', [1, 2, 3])->get('products');                        # in the list
DB::whereBetween('price', 10, 50)->get('products');                   # between
```

> **Note**
> `or` connects the next condition, so it is written at the end of the first one.

## Insert, Update, Delete <a name="insert-update-delete"></a>

```php
DB::insert('products', ['name' => 'Pen', 'price' => 12.5, 'stock' => 40]);

$id = DB::insertID();

DB::where('id', $id)->update('products', ['price' => 15]);

DB::where('id', $id)->increment('products', 'stock', 5);   # adds 5 to the stock

DB::where('id', $id)->delete('products');
```

> **Warning**
> Do not forget `where()` before `update()` and `delete()`. Without a condition, the whole table is affected.

## Joining Tables <a name="joining-tables"></a>

```php
$rows = DB::select('products.name', 'categories.title')
          ->leftJoin('categories.id', 'products.category_id')
          ->get('products')
          ->result();
```

## Example: Product List With Pagination <a name="example-product-list-with-pagination"></a>

```shell
Projects/Frontend/Controllers/Products.php
```

```php
<?php namespace Project\Controllers;

use DB, View, Masterpage;

class Products extends Controller
{
    public function main()
    {
        Masterpage::title('Products');

        $products = DB::orderBy('id', 'desc')->limit(NULL, 10)->get('products');

        View::products($products->result())
            ->pagination($products->pagination());
    }
}
```

```shell
Projects/Frontend/Views/Products/main.wizard.php
```

```html
<table>
@foreach( $products as $product )
    <tr>
        <td>{{{ $product->name }}}</td>
        <td>{{ $product->price }}</td>
    </tr>
@endforeach
</table>

{{ $pagination }}
```

`limit(NULL, 10)` shows 10 records per page and reads the current page from the end of the address by itself.

## Seeing the Query <a name="seeing-the-query"></a>

If you do not get the result you expect, look at the SQL and the error:

```php
$products = DB::where('id', 5)->get('products');

echo $products->stringQuery();
echo $products->error();
```

More details (in Turkish): [General Methods](https://docs.znframework.com/database-usage/veritabani-kutuphanesi-bolum-1), [Conditions](https://docs.znframework.com/database-usage/veritabani-kosul-deyimleri), [Joins](https://docs.znframework.com/database-usage/veritabani-birlestirme-deyimleri)
