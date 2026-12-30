# Veritabanı: Listeleme, Ekleme, Güncelleme, Silme

- [Bağlantı](#baglanti)
- [Kayıtları Çekmek](#cekmek)
- [Koşul Yazmak](#kosul)
- [Ekleme, Güncelleme, Silme](#yazmak)
- [Tabloları Birleştirmek](#join)
- [Örnek: Sayfalı Ürün Listesi](#ornek)
- [Sorguyu Görmek](#hata)

## Bağlantı <a name="baglanti"></a>

`Projects/Frontend/Config/Database.php` içinde:

```php
'database' =>
[
    'driver'   => 'mysqli',
    'host'     => 'localhost',
    'database' => 'veritabani_adi',
    'user'     => 'kullanici',
    'password' => 'sifre',
```

Dosyanın kalanına dokunmanız gerekmez.

## Kayıtları Çekmek <a name="cekmek"></a>

```php
$products = DB::get('products')->result();                          # bütün kayıtlar
$product  = DB::where('id', 5)->get('products')->row();             # tek kayıt
$count    = DB::get('products')->totalRows();                       # kayıt sayısı
$names    = DB::select('id', 'name')->get('products')->result();    # belirli kolonlar
$last     = DB::orderBy('id', 'desc')->limit(5)->get('products')->result();

echo $product->name;
```

`DB::get('products')` yerine `DB::products()` de yazılabilir.

## Koşul Yazmak <a name="kosul"></a>

```php
DB::where('price >', 100)->get('products');                           # büyükse
DB::where('price >', 100)->where('stock', 0)->get('products');        # ve
DB::where('stock', 0, 'or')->where('price <', 10)->get('products');   # veya
DB::whereLike('name', 'kalem')->get('products');                      # içinde geçen
DB::whereIn('id', [1, 2, 3])->get('products');                        # listede olan
DB::whereBetween('price', 10, 50)->get('products');                   # arasında olan
```

> **Note**
> `or` bağlacı bir sonraki koşulu bağlar. Bu yüzden ilk koşulun sonuna yazılır.

## Ekleme, Güncelleme, Silme <a name="yazmak"></a>

```php
DB::insert('products', ['name' => 'Kalem', 'price' => 12.5, 'stock' => 40]);

$id = DB::insertID();

DB::where('id', $id)->update('products', ['price' => 15]);

DB::where('id', $id)->increment('products', 'stock', 5);   # stoğu 5 artırır

DB::where('id', $id)->delete('products');
```

> **Warning**
> `update()` ve `delete()` öncesinde `where()` yazmayı unutmayın. Koşul yoksa işlem bütün tabloya uygulanır.

## Tabloları Birleştirmek <a name="join"></a>

```php
$rows = DB::select('products.name', 'categories.title')
          ->leftJoin('categories.id', 'products.category_id')
          ->get('products')
          ->result();
```

## Örnek: Sayfalı Ürün Listesi <a name="ornek"></a>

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
        Masterpage::title('Ürünler');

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

`limit(NULL, 10)` her sayfada 10 kayıt gösterir ve hangi sayfada olunduğunu adresin sonundan kendisi okur.

## Sorguyu Görmek <a name="hata"></a>

Beklediğiniz sonucu alamıyorsanız çalışan SQL'e ve hataya bakın:

```php
$products = DB::where('id', 5)->get('products');

echo $products->stringQuery();
echo $products->error();
```

Ayrıntılar: [Genel Yöntemler](https://docs.znframework.com/database-usage/veritabani-kutuphanesi-bolum-1), [Koşul Deyimleri](https://docs.znframework.com/database-usage/veritabani-kosul-deyimleri), [Birleştirme](https://docs.znframework.com/database-usage/veritabani-birlestirme-deyimleri)
