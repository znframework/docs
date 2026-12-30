# Kontrolcü, Görünüm ve Adres

- [Adres Nasıl Çalışır](#adres)
- [Adresten Değer Almak ve Görünüme Göndermek](#parametre)
- [Görünüme Veri Göndermek](#veri)
- [Bağlantı ve Yönlendirme](#baglanti)
- [Her Sayfada Çalışacak Kod](#baslangic)
- [Özel Adres Tanımlamak](#rota)

## Adres Nasıl Çalışır <a name="adres"></a>

```shell
localhost/Blog/detail/5
```

| Bölüm | Anlamı |
|---|---|
| `Blog` | `Controllers/Blog.php` kontrolcüsü |
| `detail` | Kontrolcünün `detail()` yöntemi. Yazılmazsa `main()` çalışır |
| `5` | Yönteme giden ilk parametre |

`detail()` çalıştığında `Views/Blog/detail.wizard.php` görünümü kendiliğinden yüklenir.

## Adresten Değer Almak ve Görünüme Göndermek <a name="parametre"></a>

```shell
Projects/Frontend/Controllers/Blog.php
```

```php
<?php namespace Project\Controllers;

use View, Masterpage;

class Blog extends Controller
{
    protected $posts = [1 => 'İlk Yazı', 2 => 'İkinci Yazı'];

    public function main()
    {
        Masterpage::title('Blog');

        View::posts($this->posts);
    }

    public function detail($id = NULL)
    {
        if( ! isset($this->posts[$id]) )
        {
            redirect('Blog');
        }

        View::title($this->posts[$id]);
    }
}
```

## Görünüme Veri Göndermek <a name="veri"></a>

`View::posts(...)` ile gönderilen veri görünümde `$posts` olur.

```shell
Projects/Frontend/Views/Blog/main.wizard.php
```

```html
<ul>
@foreach( $posts as $id => $title )
    <li><a href="{{ URL::site('Blog/detail/' . $id) }}">{{ $title }}</a></li>
@endforeach
</ul>
```

```shell
Projects/Frontend/Views/Blog/detail.wizard.php
```

```html
<h1>{{ $title }}</h1>
```

## Bağlantı ve Yönlendirme <a name="baglanti"></a>

```php
URL::site('Blog/detail/1');   # http://localhost/Blog/detail/1
URL::base('robots.txt');      # http://localhost/robots.txt
URI::segment(2);              # adresin 2. bölümü: detail
redirect('Blog');             # Blog sayfasına yönlendirir ve kodu bitirir
redirect(URL::prev());        # geldiği sayfaya geri gönderir
```

> **Note**
> Adresleri elle yazmak yerine `URL::site()` kullanın. Proje başka bir dizine ya da alan adına taşındığında bağlantılar bozulmaz.

## Her Sayfada Çalışacak Kod <a name="baslangic"></a>

`Controllers/Initialize.php` içindeki `main()` bütün kontrolcülerden önce çalışır. Oturum kontrolü, ortak veriler ve tema ayarı için uygun yer burasıdır.

```php
public function main()
{
    View::siteName('Örnek Site');   # artık bütün görünümlerde $siteName var
}
```

## Özel Adres Tanımlamak <a name="rota"></a>

```shell
Projects/Frontend/Routes/Routes.php
```

```php
<?php

Route::show404('Home/s404');

Route::change('yazilar')->uri('Blog/main');
Route::change('yazi/:numeric')->uri('Blog/detail');
```

Artık `localhost/yazi/1` adresi `localhost/Blog/detail/1` ile aynı sayfayı açar.

Ayrıntılar: [Kontrolcüler](https://docs.znframework.com/the-basics/kontrolculer), [Görünümler](https://docs.znframework.com/the-basics/gorunumler), [Rotalar](https://docs.znframework.com/the-basics/rotalar)
