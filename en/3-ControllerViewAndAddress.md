# Controller, View and Address

- [How Addresses Work](#how-addresses-work)
- [Getting a Value From the Address](#getting-a-value-from-the-address)
- [Sending Data to the View](#sending-data-to-the-view)
- [Links and Redirects](#links-and-redirects)
- [Code That Runs on Every Page](#code-that-runs-on-every-page)
- [Defining a Custom Address](#defining-a-custom-address)

## How Addresses Work <a name="how-addresses-work"></a>

```shell
localhost/Blog/detail/5
```

| Part | Meaning |
|---|---|
| `Blog` | The `Controllers/Blog.php` controller |
| `detail` | The `detail()` method of the controller. If it is omitted, `main()` runs |
| `5` | The first parameter passed to the method |

When `detail()` runs, the `Views/Blog/detail.wizard.php` view is loaded automatically.

## Getting a Value From the Address <a name="getting-a-value-from-the-address"></a>

```shell
Projects/Frontend/Controllers/Blog.php
```

```php
<?php namespace Project\Controllers;

use View, Masterpage;

class Blog extends Controller
{
    protected $posts = [1 => 'First Post', 2 => 'Second Post'];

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

## Sending Data to the View <a name="sending-data-to-the-view"></a>

Data sent with `View::posts(...)` becomes `$posts` in the view.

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

## Links and Redirects <a name="links-and-redirects"></a>

```php
URL::site('Blog/detail/1');   # http://localhost/Blog/detail/1
URL::base('robots.txt');      # http://localhost/robots.txt
URI::segment(2);              # second part of the address: detail
redirect('Blog');             # redirects to Blog and stops the code
redirect(URL::prev());        # goes back to the previous page
```

> **Note**
> Use `URL::site()` instead of writing addresses by hand. Your links keep working when the project moves to another directory or domain.

## Code That Runs on Every Page <a name="code-that-runs-on-every-page"></a>

`main()` in `Controllers/Initialize.php` runs before all controllers. It is the right place for session checks, shared data and the theme setting.

```php
public function main()
{
    View::siteName('Example Site');  # $siteName is now available in all views
}
```

## Defining a Custom Address <a name="defining-a-custom-address"></a>

```shell
Projects/Frontend/Routes/Routes.php
```

```php
<?php

Route::show404('Home/s404');

Route::change('posts')->uri('Blog/main');
Route::change('post/:numeric')->uri('Blog/detail');
```

Now `localhost/post/1` opens the same page as `localhost/Blog/detail/1`.

More details (in Turkish): [Controllers](https://docs.znframework.com/the-basics/kontrolculer), [Views](https://docs.znframework.com/the-basics/gorunumler), [Routes](https://docs.znframework.com/the-basics/rotalar)
