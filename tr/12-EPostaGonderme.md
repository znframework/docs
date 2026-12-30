# E-posta Gönderme

- [Ayarlar](#ayarlar)
- [Göndermek](#gondermek)
- [Şablonla Göndermek](#sablon)
- [Gitmiyorsa](#hata)

## Ayarlar <a name="ayarlar"></a>

`Projects/Frontend/Config/Services.php` içindeki `email` bölümünü doldurun:

```php
'smtp' =>
[
    'host'     => 'mail.example.com',
    'user'     => 'bilgi@example.com',
    'password' => 'sifre',
    'port'     => 587,
    'encode'   => 'tls',
```

```php
'general' =>
[
    'senderMail' => 'bilgi@example.com',
    'senderName' => 'Örnek Site',
```

## Göndermek <a name="gondermek"></a>

```php
Email::to('ali@example.com', 'Ali')->send('Merhaba', '<b>Hoş geldin</b>');
```

Kopya ve ek dosya ile:

```php
Email::to('ali@example.com')
     ->cc('muhasebe@example.com')
     ->attachment(FILES_DIR . 'fatura.pdf')
     ->subject('Faturanız')
     ->message('Faturanız ektedir.')
     ->send();
```

## Şablonla Göndermek <a name="sablon"></a>

Uzun e-postaların metnini görünümde tutun.

```shell
Projects/Frontend/Views/Emails/welcome.wizard.php
```

```html
<h1>Hoş geldin {{{ $name }}}</h1>
<p>Üyeliğin açıldı.</p>
```

```php
$content = Import::usable()->view('Emails/welcome', ['name' => 'Ali']);

Email::to('ali@example.com')->send('Hoş geldin', $content);
```

## Gitmiyorsa <a name="hata"></a>

```php
if( ! Email::to('ali@example.com')->send('Deneme', 'Deneme') )
{
    output( Email::error() );
}
```

En sık nedenler: yanlış `port` ve `encode` ikilisi (587 için `tls`, 465 için `ssl`), sunucunun dışarıya e-posta portunu kapatmış olması ve gönderici adresinin SMTP kullanıcısından farklı olması.

> **Note**
> E-posta göndermek birkaç saniye sürebilir. Kullanıcıyı bekletmemek için [asenkron işlem](15-KonsolZamanlanmisVeAsenkron.md#asenkron) kullanın.

Ayrıntılar: [E-posta Kütüphanesi](https://docs.znframework.com/remote-services/mail-kutuphanesi)
