# Kurulum ve Ayarlar

- [Kurulum](#kurulum)
- [Adres Yapısı Çalışmıyorsa](#adres)
- [En Çok Kullanılan Ayarlar](#ayarlar)
- [Ayarı Kod İçinden Okumak](#ayar-okumak)

## Kurulum <a name="kurulum"></a>

**Composer ile:**

```shell
composer create-project znframework/znframework proje-adi
```

**Composer olmadan:** [Fullpack Edition](https://github.com/znframework/fullpack-edition) dosyalarını indirip web dizinine açın. Bütün kütüphaneler içindedir.

Tarayıcıdan projeyi açtığınızda karşılama sayfası geliyorsa kurulum tamamdır.

```shell
localhost/proje-adi
```

## Adres Yapısı Çalışmıyorsa <a name="adres"></a>

Ana sayfa açılıyor ama diğer sayfalar 404 veriyorsa Apache tarafında iki şeyi kontrol edin:

- `mod_rewrite` açık olmalı.
- İlgili dizinde `AllowOverride All` yazmalı.

Linux sunucuda dosya yazma hatası alıyorsanız proje dizininin sahibi web sunucusunun kullanıcısı olmalıdır.

```shell
chown -R www-data:www-data /var/www/html/proje-adi
```

## En Çok Kullanılan Ayarlar <a name="ayarlar"></a>

Ayar dosyaları `Projects/Frontend/Config/` dizinindedir.

| Ne yapmak istiyorum? | Dosya | Anahtar |
|---|---|---|
| Veritabanına bağlanmak | `Database.php` | `database` |
| Açılış sayfasını değiştirmek | `Routing.php` | `openController` |
| Varsayılan dili değiştirmek | `Project.php` | `language` |
| Saat dilimini değiştirmek | `Project.php` | `timezone` |
| Hataları gizlemek | `Project.php` | `mode` |
| E-posta sunucusunu yazmak | `Services.php` | `email` |
| Kullanıcı tablosunu tanıtmak | `Auth.php` | `matching` |

Yayına alırken `Project.php` içinde şu iki ayarı mutlaka yapın:

```php
'mode' => 'publication',
'key'  => 'buraya-size-ozel-uzun-bir-metin',
```

> **Warning**
> `key` kullanıcı şifrelerinin kodlanmasında kullanılır. Kullanıcılar kayıt olmaya başladıktan sonra değiştirirseniz eski şifreler geçersiz olur.

## Ayarı Kod İçinden Okumak <a name="ayar-okumak"></a>

```php
Config::get('Project', 'language');           # en
Config::set('Project', 'language', 'tr');     # yalnızca bu istek için değişir
```

Ayrıntılar: [Kurulum Talimatları](https://docs.znframework.com/getting-started/kurulum-talimatlari), [Yapılandırma Yöntemleri](https://docs.znframework.com/the-basics/yapilandirmalar)
