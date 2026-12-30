# Kullanıcı Girişi ve Yetkiler

- [Tabloyu Tanıtmak](#ayar)
- [Kayıt, Giriş ve Çıkış](#giris)
- [Sayfayı Girişe Kapatmak](#korumak)
- [Rollere Göre Yetki](#yetki)

## Tabloyu Tanıtmak <a name="ayar"></a>

Önce bir kullanıcı tablosu oluşturun:

```php
DBForge::createTable('users',
[
    'id'       => [DB::int(11), DB::primaryKey(), DB::autoIncrement()],
    'email'    => [DB::varchar(255)],
    'password' => [DB::varchar(255)],
    'role_id'  => [DB::int(11)]
]);
```

Sonra `Projects/Frontend/Config/Auth.php` içinde bu tabloyu bildirin. Kullanmadığınız kolonları boş bırakın.

```php
'matching' =>
[
    'table'   => 'users',
    'columns' =>
    [
        'username' => 'email',
        'password' => 'password',
        'email'    => 'email',
```

## Kayıt, Giriş ve Çıkış <a name="giris"></a>

```shell
Projects/Frontend/Controllers/Account.php
```

```php
<?php namespace Project\Controllers;

use Post, User, View, Security;

class Account extends Controller
{
    public function register()
    {
        $error = NULL;

        if( Post::send() && Security::validCSRFTokenKey() )
        {
            User::register
            ([
                'email'    => Post::email(),
                'password' => Post::password(),
                'role_id'  => 2
            ]);

            $error = User::error() ?: 'Kayıt tamamlandı.';
        }

        View::message($error);
    }

    public function login()
    {
        $error = NULL;

        if( Post::send() && Security::validCSRFTokenKey() )
        {
            if( User::login(Post::email(), Post::password()) )
            {
                redirect('Account/profile');
            }

            $error = User::error();
        }

        View::message($error);
    }

    public function profile()
    {
        if( ! User::isLogin() )
        {
            redirect('Account/login');
        }

        View::user(User::data());
    }

    public function logout()
    {
        User::logout('Account/login');
    }
}
```

```shell
Projects/Frontend/Views/Account/register.wizard.php
```

```html
<p>{{ $message }}</p>

@Form::csrf()->open('register')
    E-posta: @Form::text('email')
    Şifre: @Form::password('password')
    @Form::submit('send', 'Kayıt Ol')
@Form::close()
```

```shell
Projects/Frontend/Views/Account/login.wizard.php
```

```html
<p>{{ $message }}</p>

@Form::csrf()->open('login')
    E-posta: @Form::text('email')
    Şifre: @Form::password('password')
    @Form::submit('send', 'Giriş Yap')
@Form::close()
```

```shell
Projects/Frontend/Views/Account/profile.wizard.php
```

```html
<p>Hoş geldin {{{ $user->email }}}</p>
<a href="{{ URL::site('Account/logout') }}">Çıkış</a>
```

> **Note**
> Şifreyi kendiniz kodlamayın. `register()` kaydederken, `login()` karşılaştırırken bunu yapar.

## Sayfayı Girişe Kapatmak <a name="korumak"></a>

Görünümde bir bölümü yalnızca giriş yapanlara göstermek için:

```html
@login()
    <a href="{{ URL::site('Account/logout') }}">Çıkış</a>
@not
    <a href="{{ URL::site('Account/login') }}">Giriş</a>
@endlogin
```

## Rollere Göre Yetki <a name="yetki"></a>

`Projects/Frontend/Config/Auth.php` içinde hangi rolün hangi sayfaya giremeyeceğini yazın:

```php
'page' =>
[
    1 => 'all',                               # her sayfaya girer
    2 => ['noperm' => ['Account/delete']],    # yalnızca bu sayfaya giremez
    3 => 'any'                                # hiçbir sayfaya giremez
],
```

Kontrolü `Controllers/Initialize.php` içinde bir kez yapmanız yeterlidir:

```php
public function main()
{
    if( CURRENT_CONTROLLER !== 'Home' && User::isLogin() && ! Permission::page(User::data()->role_id) )
    {
        redirect('Home');
    }
}
```

`Home` kontrol dışında bırakıldı, yoksa yetkisi olmayan kullanıcı sürekli aynı sayfaya yönlendirilir.

> **Warning**
> Butonu gizlemek yetki kontrolü değildir. Kullanıcı adresi elle yazabilir, bu yüzden sayfanın kendisi de kontrol edilmelidir.

Ayrıntılar: [Kullanıcı Kütüphanesi](https://docs.znframework.com/user-operations/tekil-kullanici-kutuphanesi), [Yetkilendirme](https://docs.znframework.com/user-operations/yetkilendirme-kutuphanesi)
