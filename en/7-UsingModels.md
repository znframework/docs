# Using Models

- [Creating a Model](#creating-a-model)
- [Using It](#using-it)
- [Adding Your Own Method](#adding-your-own-method)

A model keeps everything about a table in one file, so you do not repeat the table name.

## Creating a Model <a name="creating-a-model"></a>

```shell
Projects/Frontend/Models/ProductModel.php
```

```php
<?php

class InternalProductModel extends GrandModel
{
    const table = 'products';

    public function cheap($price = 20)
    {
        return $this->where('price <', $price)->orderBy('price', 'asc')->result();
    }
}
```

> **Note**
> The `Internal` prefix of the class name lets you call the model as `ProductModel::`. Do not add it to the file name.

## Using It <a name="using-it"></a>

```php
ProductModel::result();                                 # all records
ProductModel::where('id', 5)->row();                    # single record
ProductModel::insert(['name' => 'Eraser', 'price' => 5]);
ProductModel::where('id', 5)->update(['price' => 7]);
ProductModel::where('id', 5)->delete();
```

Short syntax with a column name:

```php
ProductModel::rowId(5);                       # record with id 5
ProductModel::updateId(['price' => 7], 5);    # updates the record with id 5
ProductModel::deleteId(5);                    # deletes the record with id 5
```

## Adding Your Own Method <a name="adding-your-own-method"></a>

To call the `cheap()` method above from a controller:

```shell
Projects/Frontend/Controllers/Catalog.php
```

```php
<?php namespace Project\Controllers;

use ProductModel, View;

class Catalog extends Controller
{
    public function main()
    {
        View::products(ProductModel::cheap(50));
    }
}
```

```shell
Projects/Frontend/Views/Catalog/main.wizard.php
```

```html
@foreach( $products as $product )
    <p>{{{ $product->name }}}: {{ $product->price }}</p>
@endforeach
```

More details (in Turkish): [Models](https://docs.znframework.com/the-basics/modeller), [Grand Model](https://docs.znframework.com/database-usage/dev-model-genisletmesi)
