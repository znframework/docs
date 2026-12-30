# Çoklu Dil

- [Kelimeleri Eklemek](#eklemek)
- [Sayfada Kullanmak](#kullanmak)
- [Dil Değiştirmek](#degistirmek)

## Kelimeleri Eklemek <a name="eklemek"></a>

Her kelimenin bir anahtarı ve her dilde bir karşılığı olur.

```php
ML::insert('tr', ['home' => 'Ana Sayfa', 'contact' => 'İletişim']);
ML::insert('en', ['home' => 'Home', 'contact' => 'Contact']);
```

Bu kod bir kez çalıştırılır. Kelimeler `Projects/Frontend/Languages/ml/` dizinine kaydedilir. Kelimeleri tarayıcıdan yönetmek isterseniz bir görünüme `{{ ML::grid() }}` yazın.

```php
ML::update('tr', 'home', 'Anasayfa');
ML::delete('tr', 'eski-anahtar');
```

## Sayfada Kullanmak <a name="kullanmak"></a>

```shell
Projects/Frontend/Controllers/Menu.php
```

```php
<?php namespace Project\Controllers;

use Lang, View, ML;

class Menu extends Controller
{
    public function main()
    {
        View::lang(ML::keys());
    }

    public function language($code = 'tr')
    {
        if( in_array($code, ['tr', 'en']) )
        {
            Lang::set($code);
        }

        redirect('Menu');
    }
}
```

```shell
Projects/Frontend/Views/Menu/main.wizard.php
```

```html
<a href="{{ URL::site('Home') }}">{{ $lang->home }}</a>
<a href="{{ URL::site('Contact') }}">{{ $lang->contact }}</a>

<a href="{{ URL::site('Menu/language/tr') }}">Türkçe</a>
<a href="{{ URL::site('Menu/language/en') }}">English</a>
```

> **Note**
> `View::lang(ML::keys());` satırını `Controllers/Initialize.php` içine taşırsanız `$lang` bütün sayfalarda kullanılabilir.

Tek kelime için `ML::select('home')` yeterlidir.

## Dil Değiştirmek <a name="degistirmek"></a>

```php
Lang::set('en');    # dili değiştirir ve hatırlar
Lang::get();        # en
```

Sitenin ilk açılıştaki dili `Projects/Frontend/Config/Project.php` içindeki `language` ayarıdır.

Ayrıntılar: [Çoklu Dil](https://docs.znframework.com/encoding-support-libraries/coklu-dil-kutuphanesi), [Dosya Dil](https://docs.znframework.com/encoding-support-libraries/dosya-dil-kutuphanesi)
