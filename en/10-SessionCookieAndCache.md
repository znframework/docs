# Session, Cookie and Cache

- [Which One Should I Use](#which-one-should-i-use)
- [Session](#session)
- [Cookie](#cookie)
- [Cache](#cache)

## Which One Should I Use <a name="which-one-should-i-use"></a>

| Need | Use |
|---|---|
| Short lived data of one user, such as a basket or a temporary message | `Session` |
| A preference that stays after the browser is closed | `Cookie` |
| A result that takes long to calculate and is the same for everyone | `Cache` |

## Session <a name="session"></a>

```php
Session::insert('basket', [5, 8]);
Session::select('basket');      # [5, 8]
Session::delete('basket');
```

## Cookie <a name="cookie"></a>

```php
Cookie::insert('theme', 'dark', 60 * 60 * 24 * 30);   # 30 days
Cookie::select('theme');                              # dark
Cookie::delete('theme');
```

> **Warning**
> A cookie must be written before any output is sent to the page, so use it in the controller, not in the view. Do not write secrets such as passwords to a cookie.

## Cache <a name="cache"></a>

```shell
Projects/Frontend/Controllers/Stats.php
```

```php
<?php namespace Project\Controllers;

use DB, Cache, View;

class Stats extends Controller
{
    public function main()
    {
        if( ! $total = Cache::select('product-total') )
        {
            $total = DB::get('products')->totalRows();

            Cache::insert('product-total', $total, 60 * 10);   # keep for 10 minutes
        }

        View::total($total);
    }
}
```

```shell
Projects/Frontend/Views/Stats/main.wizard.php
```

```html
<p>Total products: {{ $total }}</p>
```

To refresh the data without waiting when it changes:

```php
Cache::delete('product-total');   # only this record
Cache::clean();                   # everything
```

More details (in Turkish): [Session](https://docs.znframework.com/data-storage-libraries/oturum-kutuphanesi), [Cookies](https://docs.znframework.com/data-storage-libraries/cerez-kutuphanesi), [Cache](https://docs.znframework.com/data-storage-libraries/on-bellekleme-kutuphanesi)
