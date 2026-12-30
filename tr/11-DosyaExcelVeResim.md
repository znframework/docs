# Dosya Yükleme, Excel ve Resim

- [Örnek: Resim Yüklemek](#yukleme)
- [Resmi Küçültmek](#resim)
- [Excel'e Aktarmak](#excel)
- [CSV Okumak](#csv)
- [Dosya İşlemleri](#dosya)

## Örnek: Resim Yüklemek <a name="yukleme"></a>

```shell
Projects/Frontend/Views/Gallery/main.wizard.php
```

```html
<p>{{ $message }}</p>

@Form::enctype('multipart')->csrf()->open('gallery')
    @Form::file('photo')
    @Form::submit('send', 'Yükle')
@Form::close()
```

```shell
Projects/Frontend/Controllers/Gallery.php
```

```php
<?php namespace Project\Controllers;

use Post, Upload, View, Security;

class Gallery extends Controller
{
    public function main()
    {
        $message = NULL;

        if( Post::send() && Security::validCSRFTokenKey() )
        {
            Upload::extensions('jpg', 'jpeg', 'png')
                  ->mimes('image/jpeg', 'image/png')
                  ->maxsize('2MB')
                  ->convertName()
                  ->start('photo');

            $message = Upload::error() ?: 'Yüklendi: ' . Upload::info()->encodeName;
        }

        View::message($message);
    }
}
```

Dosyalar `Projects/Frontend/Resources/Uploads/` dizinine kaydedilir. `convertName()` dosya adındaki Türkçe karakter ve boşlukları temizler. Veritabanına `Upload::info()->encodeName` değerini yazın.

> **Warning**
> Yalnızca uzantıya güvenmeyin. `mimes()` dosyanın gerçek türünü de kontrol eder.

## Resmi Küçültmek <a name="resim"></a>

```php
$small = Thumb::path(UPLOADS_DIR . 'photo.jpg')->resize(300, 200)->create();

echo Html::image($small);
```

Küçük kopya bir kez oluşturulur, sonraki çağrılarda hazır dosya kullanılır. Asıl resim değişmez.

## Excel'e Aktarmak <a name="excel"></a>

```shell
Projects/Frontend/Controllers/Export.php
```

```php
<?php namespace Project\Controllers;

use DB, Excel;

class Export extends Controller
{
    public function main()
    {
        $rows = [['Ürün', 'Fiyat']];

        foreach( DB::get('products')->result() as $product )
        {
            $rows[] = [$product->name, $product->price];
        }

        Excel::arrayToCSV($rows, 'urunler', true);

        exit;
    }
}
```

Excel bu dosyayı doğrudan açar. Üçüncü parametredeki `true` Türkçe karakterlerin Excel'de doğru görünmesini sağlar. `exit` yazmazsanız sayfanın HTML içeriği de dosyaya eklenir.

## CSV Okumak <a name="csv"></a>

```php
$rows = Excel::CSVToArray('liste.csv');                    # ayraç ;
$rows = Excel::delimiter(',')->CSVToArray('liste.csv');    # ayraç ,
```

## Dosya İşlemleri <a name="dosya"></a>

```php
File::write(FILES_DIR . 'not.txt', 'Merhaba');    # yazar
File::append(FILES_DIR . 'not.txt', ' Dünya');    # sonuna ekler
File::read(FILES_DIR . 'not.txt');                # okur
File::delete(FILES_DIR . 'not.txt');              # siler
Folder::files(FILES_DIR);                         # dizindeki dosyalar
```

Ayrıntılar: [Yükleme](https://docs.znframework.com/filesystem/yukleme-kutuphanesi), [Excel](https://docs.znframework.com/filesystem/excel-kutuphanesi), [Resim İşleme](https://docs.znframework.com/image-processing-libraries/resim-isleme-kutuphanesi)
