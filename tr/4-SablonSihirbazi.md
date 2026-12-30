# Şablon Sihirbazı ve Masterpage

- [Yazdırmak](#yazdirmak)
- [Koşul ve Döngü](#kosul)
- [Ortak Sayfa Düzeni](#masterpage)
- [JavaScript İçinde Kullanmak](#javascript)

Adı `.wizard.php` ile biten görünümlerde aşağıdaki kısa yazımlar kullanılır.

## Yazdırmak <a name="yazdirmak"></a>

| Yazım | Sonuç |
|---|---|
| `{{ $name }}` | Değeri olduğu gibi yazdırır |
| `{{{ $name }}}` | HTML karakterlerini çevirerek yazdırır |
| `@$name:` | `{{ $name }}` ile aynıdır |
| `{[ $total = 5; ]}` | PHP kodu çalıştırır, yazdırmaz |
| `{-- not --}` | Açıklama |

> **Warning**
> Kullanıcının yazdığı bir metni her zaman üç parantezle yazdırın: `{{{ $comment }}}`. İki parantez metnin içindeki HTML ve JavaScript kodunu olduğu gibi basar.

## Koşul ve Döngü <a name="kosul"></a>

```shell
Projects/Frontend/Controllers/Team.php
```

```php
<?php namespace Project\Controllers;

use View, Masterpage;

class Team extends Controller
{
    public function main()
    {
        Masterpage::title('Ekip');

        View::people(['Ayşe' => 'Tasarım', 'Mehmet' => 'Yazılım'])
            ->guests([]);
    }
}
```

```shell
Projects/Frontend/Views/Team/main.wizard.php
```

```html
@if( count($people) > 1 )
    <p>{{ count($people) }} kişiyiz.</p>
@else
    <p>Tek kişiyim.</p>
@endif

@foreach( $people as $name => $job )
    <p>{{{ $name }}} - {{{ $job }}}</p>
@endforeach

@forelse( $guests as $guest )
    <p>{{{ $guest }}}</p>
@empty
    <p>Misafir yok.</p>
@endforelse

@view('Team/note')
```

Bir görünümün içine başka bir görünüm `@view()` ile eklenir:

```shell
Projects/Frontend/Views/Team/note.wizard.php
```

```html
<small>Bu bölüm ayrı bir dosyadan geldi.</small>
```

## Ortak Sayfa Düzeni <a name="masterpage"></a>

Her sayfada tekrar eden üst ve alt bölümleri `Views/Sections/body.wizard.php` içine bir kez yazın. O an açılan sayfanın içeriği `@view` yazan yere gelir.

```shell
Projects/Frontend/Views/Sections/body.wizard.php
```

```html
<header>Örnek Site</header>

<main>
@view
</main>

<footer>Alt bölüm</footer>
```

Sayfa başlığı ve etiketler kontrolcüden verilir:

```php
Masterpage::title('Ürünler');
Masterpage::meta(['name:description' => 'Ürün listemiz']);
```

`<head>` içine girecek CSS ve JS dosyalarını `Views/Sections/head.wizard.php` dosyasına ekleyin.

## JavaScript İçinde Kullanmak <a name="javascript"></a>

PHP değerini JavaScript'e geçirmek için:

```html
<script>
var saveUrl = "{{ URL::site('Team/save') }}";
</script>
```

Vue gibi kütüphanelerin `{{ }}` yazımı sihirbazla çakışır. Onlar için `[{ message }]` yazın, sayfaya `{{ message }}` olarak çıkar.

Ayrıntılar: [Şablon Sihirbazı](https://docs.znframework.com/frontend-design/sablon-sihirbazi), [Masterpage](https://docs.znframework.com/frontend-design/ustsayfa-kullanimi)
