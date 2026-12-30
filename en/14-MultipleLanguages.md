# Multiple Languages

- [Adding Words](#adding-words)
- [Using Them on a Page](#using-them-on-a-page)
- [Changing the Language](#changing-the-language)

## Adding Words <a name="adding-words"></a>

Every word has a key and a value in each language.

```php
ML::insert('tr', ['home' => 'Ana Sayfa', 'contact' => 'İletişim']);
ML::insert('en', ['home' => 'Home', 'contact' => 'Contact']);
```

Run this code once. The words are saved in the `Projects/Frontend/Languages/ml/` directory. To manage them in the browser, write `{{ ML::grid() }}` in a view.

```php
ML::update('tr', 'home', 'Anasayfa');
ML::delete('tr', 'old-key');
```

## Using Them on a Page <a name="using-them-on-a-page"></a>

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
> If you move the `View::lang(ML::keys());` line to `Controllers/Initialize.php`, you can use `$lang` on every page.

For a single word, `ML::select('home')` is enough.

## Changing the Language <a name="changing-the-language"></a>

```php
Lang::set('en');    # changes the language and remembers it
Lang::get();        # en
```

The language used on the first visit is the `language` setting in `Projects/Frontend/Config/Project.php`.

More details (in Turkish): [Multiple Languages](https://docs.znframework.com/encoding-support-libraries/coklu-dil-kutuphanesi), [File Based Language](https://docs.znframework.com/encoding-support-libraries/dosya-dil-kutuphanesi)
