# Konsol, Zamanlanmış Görev ve Asenkron İşlem

- [Hazır Komutlar](#hazir)
- [Kendi Komutunuzu Yazmak](#komut)
- [Zamanlanmış Görev](#zamanlanmis)
- [Asenkron İşlem](#asenkron)

## Hazır Komutlar <a name="hazir"></a>

Komutlar projenin kök dizininde çalıştırılır.

| Komut | İşlevi |
|---|---|
| `php zerocore create-controller Orders` | Kontrolcü oluşturur |
| `php zerocore create-grand-model Orders` | Model oluşturur |
| `php zerocore create-migration Orders` | Göç dosyası oluşturur |
| `php zerocore generate-project-key` | Projeye özel anahtar üretir |
| `php zerocore clean-cache` | Ön belleği temizler |
| `php zerocore upgrade` | ZN'yi günceller |
| `php zerocore undo-upgrade` | Son güncellemeyi geri alır |

`Frontend` dışındaki bir proje için araya proje adını yazın:

```shell
php zerocore project-name Backend create-controller Orders
```

## Kendi Komutunuzu Yazmak <a name="komut"></a>

```shell
Projects/Frontend/Commands/Report.php
```

```php
<?php namespace Project\Commands;

use DB, File, Async;

class Report extends Command
{
    public function daily()
    {
        File::write(FILES_DIR . 'rapor.txt', 'Ürün sayısı: ' . DB::get('products')->totalRows());
    }

    public function background($procId)
    {
        Async::process($procId, function($data)
        {
            File::write(FILES_DIR . $data['file'], 'Arka planda hazırlandı.');

        }, true);
    }
}
```

```shell
php zerocore Report:daily
```

> **Warning**
> Komutlarda `Controllers/Initialize.php` çalışmaz. Orada yaptığınız bir ayara ihtiyacınız varsa komutun içinde de yapın.

## Zamanlanmış Görev <a name="zamanlanmis"></a>

Linux sunucuda çalışır ve sunucuda crontab kurulu olmalıdır. Aşağıdaki kodu bir kez çalıştırmanız yeterlidir.

```php
Crontab::daily()->command('Report:daily');                          # her gün
Crontab::day('monday')->clock('10:30')->command('Report:daily');    # pazartesi 10:30
Crontab::perminute(5)->command('Report:daily');                     # 5 dakikada bir
```

```php
echo Crontab::list();    # görevleri numarasıyla listeler
Crontab::remove(1);      # 1 numaralı görevi siler
```

Windows sunucuda aynı komutu Görev Zamanlayıcı ile çalıştırın:

```shell
php zerocore Report:daily
```

## Asenkron İşlem <a name="asenkron"></a>

Uzun süren işi arka plana atar, kullanıcı beklemez. Önce `Projects/Frontend/Config/Services.php` içinde PHP yolunun doğru olduğundan emin olun:

```php
'processor' =>
[
    'driver' => 'exec',
    'path'   => '/usr/bin/php'      # Windows: C:/xampp/php/php.exe
],
```

Kontrolcüden başlatın:

```php
$procId = Async::run('Report:background', ['file' => 'sonuc.txt']);
```

Bitip bitmediğini kontrol edin:

```php
if( Async::isFinish($procId) )
{
    output( Async::getError($procId) );   # hata yoksa boş döner
}
```

Komut tarafında kodu, yukarıdaki `background()` yönteminde olduğu gibi `Async::process()` içine yazın. Gönderdiğiniz veriler `$data` dizisine gelir. Son parametredeki `true` oluşan hatanın kaydedilmesini sağlar.

Ayrıntılar: [Konsol Komutları](https://docs.znframework.com/local-services/konsol-komutlari), [Crontab](https://docs.znframework.com/local-services/zamanlanmis-gorevler-kutuphanesi), [Asenkron İşlemler](https://docs.znframework.com/local-services/asenkron-islemler)
