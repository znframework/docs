# Form, Doğrulama ve Güvenlik

- [Örnek: İletişim Formu](#ornek)
- [Sık Kullanılan Kurallar](#kurallar)
- [Form Olmadan Veri Kontrolü](#validator)
- [Gelen Veriyi Okumak](#veri)
- [Güvenlik İçin Üç Kural](#guvenlik)

## Örnek: İletişim Formu <a name="ornek"></a>

```shell
Projects/Frontend/Views/Contact/main.wizard.php
```

```html
@if( $error )
    <div class="error">{{ $error }}</div>
@endif

@if( $success )
    <div class="success">Mesajınız alındı.</div>
@endif

@Form::csrf()->open('contact')

    Ad: @Form::postback()->text('name')
    E-posta: @Form::postback()->text('email')
    Mesaj: @Form::postback()->textarea('message')

    @Form::submit('send', 'Gönder')

@Form::close()
```

```shell
Projects/Frontend/Controllers/Contact.php
```

```php
<?php namespace Project\Controllers;

use Post, View, Security, Validation;

class Contact extends Controller
{
    public function main()
    {
        $error = $success = false;

        if( Post::send() && Security::validCSRFTokenKey() )
        {
            Validation::validate('required')->value('Ad')->rules('name');
            Validation::validate('required', 'email')->value('E-posta')->rules('email');
            Validation::validate('required')->compare(5, 500)->value('Mesaj')->rules('message');

            if( ! $error = Validation::error('string') )
            {
                # Burada kaydedin: DB::insert('messages', [...])
                $success = true;
            }
        }

        View::error($error)->success($success);
    }
}
```

- `postback()` hata olduğunda kullanıcının yazdıklarını formda tutar.
- `csrf()` forma gizli bir anahtar ekler, `Security::validCSRFTokenKey()` bu anahtarı kontrol eder. İkisi birlikte formun başka bir siteden gönderilmesini engeller.
- `value('Ad')` hata mesajında görünecek alan adıdır.

## Sık Kullanılan Kurallar <a name="kurallar"></a>

| Yazım | Kontrol |
|---|---|
| `validate('required')` | Boş olamaz |
| `validate('email')` | E-posta olmalı |
| `validate('numeric')` | Sayı olmalı |
| `validate('url')` | Adres olmalı |
| `compare(4, 16)` | Karakter sayısı arasında olmalı |
| `matchPassword('again')` | `again` alanıyla aynı olmalı |

## Form Olmadan Veri Kontrolü <a name="validator"></a>

```php
Validator::email('ali@example.com');   # true
Validator::numeric('12a');             # false
```

## Gelen Veriyi Okumak <a name="veri"></a>

```php
Post::name();      # formdaki name alanı
Post::all();       # bütün form
Get::page();       # adresteki ?page= değeri
```

## Güvenlik İçin Üç Kural <a name="guvenlik"></a>

1. Kullanıcıdan gelen metni sayfada `{{{ }}}` ile yazdırın.
2. Sorguyu elle birleştirmeyin. `DB::query("... '$name'")` yerine `DB::where('name', $name)` kullanın.
3. Veri değiştiren her formda `Form::csrf()` yazın ve kontrolcüde `Security::validCSRFTokenKey()` ile kontrol edin. Yalnızca `csrf()` yazmak koruma sağlamaz.

Ayrıntılar: [Form Kütüphanesi](https://docs.znframework.com/frontend-design/form-kutuphanesi), [Validasyon](https://docs.znframework.com/frontend-design/validasyon-kutuphanesi), [Güvenlik Önlemleri](https://docs.znframework.com/cryptography-security/guvenlik-onlemleri)
