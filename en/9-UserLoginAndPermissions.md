# User Login and Permissions

- [Defining the Table](#defining-the-table)
- [Register, Login and Logout](#register-login-and-logout)
- [Showing Content Only to Logged In Users](#showing-content-only-to-logged-in-users)
- [Permissions by Role](#permissions-by-role)

## Defining the Table <a name="defining-the-table"></a>

First create a user table:

```php
DBForge::createTable('users',
[
    'id'       => [DB::int(11), DB::primaryKey(), DB::autoIncrement()],
    'email'    => [DB::varchar(255)],
    'password' => [DB::varchar(255)],
    'role_id'  => [DB::int(11)]
]);
```

Then define this table in `Projects/Frontend/Config/Auth.php`. Leave the columns you do not use empty.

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

## Register, Login and Logout <a name="register-login-and-logout"></a>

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

            $error = User::error() ?: 'Registration completed.';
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
    E-mail: @Form::text('email')
    Password: @Form::password('password')
    @Form::submit('send', 'Register')
@Form::close()
```

```shell
Projects/Frontend/Views/Account/login.wizard.php
```

```html
<p>{{ $message }}</p>

@Form::csrf()->open('login')
    E-mail: @Form::text('email')
    Password: @Form::password('password')
    @Form::submit('send', 'Log In')
@Form::close()
```

```shell
Projects/Frontend/Views/Account/profile.wizard.php
```

```html
<p>Welcome {{{ $user->email }}}</p>
<a href="{{ URL::site('Account/logout') }}">Log Out</a>
```

> **Note**
> Do not encode the password yourself. `register()` does it when saving and `login()` does it when comparing.

## Showing Content Only to Logged In Users <a name="showing-content-only-to-logged-in-users"></a>

To show a part of a view only to logged in users:

```html
@login()
    <a href="{{ URL::site('Account/logout') }}">Log Out</a>
@not
    <a href="{{ URL::site('Account/login') }}">Log In</a>
@endlogin
```

## Permissions by Role <a name="permissions-by-role"></a>

In `Projects/Frontend/Config/Auth.php`, write which role cannot open which page:

```php
'page' =>
[
    1 => 'all',                               # can open every page
    2 => ['noperm' => ['Account/delete']],    # cannot open only this page
    3 => 'any'                                # cannot open any page
],
```

It is enough to check this once in `Controllers/Initialize.php`:

```php
public function main()
{
    if( CURRENT_CONTROLLER !== 'Home' && User::isLogin() && ! Permission::page(User::data()->role_id) )
    {
        redirect('Home');
    }
}
```

`Home` is left out of the check. Otherwise a user without permission would be redirected to the same page forever.

> **Warning**
> Hiding a button is not a permission check. Users can type the address by hand, so the page itself must be checked too.

More details (in Turkish): [User Library](https://docs.znframework.com/user-operations/tekil-kullanici-kutuphanesi), [Permissions](https://docs.znframework.com/user-operations/yetkilendirme-kutuphanesi)
