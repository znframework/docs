# Oturum, Çerez ve Ön Bellek

- [Hangisini Kullanmalıyım](#hangisi)
- [Oturum](#oturum)
- [Çerez](#cerez)
- [Ön Bellek](#onbellek)

## Hangisini Kullanmalıyım <a name="hangisi"></a>

| İhtiyaç | Kullanın |
|---|---|
| Sepet, geçici mesaj gibi kullanıcıya özel ve kısa süreli bilgi | `Session` |
| Tarayıcı kapansa da kalacak tercih | `Cookie` |
| Hesaplaması uzun süren, herkes için aynı sonuç | `Cache` |

## Oturum <a name="oturum"></a>

```php
Session::insert('basket', [5, 8]);
Session::select('basket');      # [5, 8]
Session::delete('basket');
```

## Çerez <a name="cerez"></a>

```php
Cookie::insert('theme', 'dark', 60 * 60 * 24 * 30);   # 30 gün
Cookie::select('theme');                              # dark
Cookie::delete('theme');
```

> **Warning**
> Çerez, sayfaya herhangi bir çıktı gönderilmeden önce yazılmalıdır. Bu yüzden görünümde değil kontrolcüde kullanın. Şifre gibi gizli bilgileri çereze yazmayın.

## Ön Bellek <a name="onbellek"></a>

```shell
Projects/Frontend/Controllers/Stats.php
```

```php
<?php namespace Project\Controllers;

use DB, Cache, View;

class Stats extends Controller
{
    public function main()
    {
        if( ! $total = Cache::select('product-total') )
        {
            $total = DB::get('products')->totalRows();

            Cache::insert('product-total', $total, 60 * 10);   # 10 dakika sakla
        }

        View::total($total);
    }
}
```

```shell
Projects/Frontend/Views/Stats/main.wizard.php
```

```html
<p>Toplam ürün: {{ $total }}</p>
```

Veri değiştiğinde beklemeden yenilemek için:

```php
Cache::delete('product-total');   # yalnızca bu kayıt
Cache::clean();                   # hepsi
```

Ayrıntılar: [Oturum](https://docs.znframework.com/data-storage-libraries/oturum-kutuphanesi), [Çerezler](https://docs.znframework.com/data-storage-libraries/cerez-kutuphanesi), [Ön Bellekleme](https://docs.znframework.com/data-storage-libraries/on-bellekleme-kutuphanesi)
