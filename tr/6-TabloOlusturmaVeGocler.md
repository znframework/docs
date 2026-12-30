# Tablo Oluşturma ve Göçler

- [Tablo Oluşturmak](#tablo)
- [Kolon İşlemleri](#kolon)
- [Göç Kullanmak](#goc)

## Tablo Oluşturmak <a name="tablo"></a>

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
DBForge::renameTable('products', 'items');   # adını değiştirir
DBForge::truncate('products');               # içini boşaltır
DBForge::dropTable('products');              # tabloyu siler
```

## Kolon İşlemleri <a name="kolon"></a>

```php
DBForge::addColumn('products', ['barcode' => [DB::varchar(50)]]);
DBForge::modifyColumn('products', ['barcode' => [DB::varchar(100)]]);
DBForge::renameColumn('products', ['barcode code' => [DB::varchar(100)]]);
DBForge::dropColumn('products', 'code');
```

Tabloda hangi kolonların olduğunu görmek için:

```php
output( DB::get('products')->columns() );
```

## Göç Kullanmak <a name="goc"></a>

Göç, tablo değişikliğini bir dosyada saklar. Projeyi başka bir bilgisayara taşıdığınızda tabloları tek komutla yeniden kurarsınız.

**1. Dosyayı oluşturun:**

```shell
php zerocore create-migration Notes
```

**2. Oluşan dosyada `up()` ve `down()` içini doldurun:**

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

**3. Çalıştırın:**

```shell
php zerocore up-migration Notes
```

Geri almak için:

```shell
php zerocore down-migration Notes
```

Ayrıntılar: [Biçimlendirme](https://docs.znframework.com/database-usage/veritabani-bicimlendirme-kutuphanesi), [Göçler](https://docs.znframework.com/database-usage/gocler), [Veri Türleri](https://docs.znframework.com/database-usage/veritabani-veri-turleri)
