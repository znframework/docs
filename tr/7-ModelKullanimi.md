# Model Kullanımı

- [Model Oluşturmak](#olusturmak)
- [Kullanmak](#kullanmak)
- [Kendi Yönteminizi Eklemek](#yontem)

Model, bir tabloyla ilgili işleri tek dosyada toplar. Tablo adını her seferinde yazmazsınız.

## Model Oluşturmak <a name="olusturmak"></a>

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
> Sınıf adının başındaki `Internal` ön eki, modeli `ProductModel::` biçiminde çağırabilmenizi sağlar. Dosya adına yazılmaz.

## Kullanmak <a name="kullanmak"></a>

```php
ProductModel::result();                                 # bütün kayıtlar
ProductModel::where('id', 5)->row();                    # tek kayıt
ProductModel::insert(['name' => 'Silgi', 'price' => 5]);
ProductModel::where('id', 5)->update(['price' => 7]);
ProductModel::where('id', 5)->delete();
```

Kolon adıyla kısa yazım:

```php
ProductModel::rowId(5);                       # id değeri 5 olan kayıt
ProductModel::updateId(['price' => 7], 5);    # id değeri 5 olanı günceller
ProductModel::deleteId(5);                    # id değeri 5 olanı siler
```

## Kendi Yönteminizi Eklemek <a name="yontem"></a>

Yukarıdaki `cheap()` yöntemini kontrolcüden çağırmak için:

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

Ayrıntılar: [Modeller](https://docs.znframework.com/the-basics/modeller), [Dev Model](https://docs.znframework.com/database-usage/dev-model-genisletmesi)
