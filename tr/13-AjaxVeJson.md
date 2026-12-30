# Ajax ve JSON

- [Örnek: Yazarken Arama](#ornek)
- [Form Göndermek](#form)
- [JSON İşlemleri](#json)
- [Başka Bir Servisi Çağırmak](#servis)

## Örnek: Yazarken Arama <a name="ornek"></a>

```shell
Projects/Frontend/Controllers/Search.php
```

```php
<?php namespace Project\Controllers;

use DB, Post;

class Search extends Controller
{
    public function main()
    {
    }

    public function find() : void
    {
        $products = DB::whereLike('name', Post::word())->limit(10)->get('products')->result();

        echo json_encode($products);
    }
}
```

> **Note**
> Yöntemin dönüş türünü `void` yazarsanız ZN yalnızca Ajax isteklerini kabul eder. Adres tarayıcıya elle yazılırsa yöntem çalışmaz.

```shell
Projects/Frontend/Views/Search/main.wizard.php
```

```html
<input type="text" id="word" placeholder="Ürün ara">
<ul id="list"></ul>

<script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
<script>
$('#word').on('keyup', function()
{
    $.post("{{ URL::site('Search/find') }}", { word: $(this).val() }, function(products)
    {
        $('#list').empty();

        $.each(products, function(index, product)
        {
            $('<li>').text(product.name).appendTo('#list');
        });

    }, 'json');
});
</script>
```

jQuery kullanmıyorsanız isteğe Ajax olduğunu belirten başlığı ekleyin:

```html
<script>
fetch("{{ URL::site('Search/find') }}",
{
    method: 'POST',
    headers: { 'X-Requested-With': 'XMLHttpRequest' },
    body: new URLSearchParams({ word: 'kalem' })
})
.then(response => response.json())
.then(products => console.log(products));
</script>
```

## Form Göndermek <a name="form"></a>

```html
<script>
$('form').on('submit', function(event)
{
    event.preventDefault();

    $.post("{{ URL::site('Search/find') }}", $(this).serialize(), function(result)
    {
        console.log(result);

    }, 'json');
});
</script>
```

## JSON İşlemleri <a name="json"></a>

```php
Json::encode(['name' => 'Kalem']);          # {"name":"Kalem"}
Json::decodeArray('{"name":"Kalem"}');      # ['name' => 'Kalem']
Json::decodeObject('{"name":"Kalem"}');     # nesne olarak
Json::check('{"name":"Kalem"}');            # geçerli mi: true
```

## Başka Bir Servisi Çağırmak <a name="servis"></a>

```php
$result = Restful::get('https://api.example.com/products');

$result = Restful::postJson('https://api.example.com/products', ['name' => 'Kalem']);
```

Ayrıntılar: [Ajax İşleme](https://docs.znframework.com/frontend-design/ajax-isleme), [Json](https://docs.znframework.com/data-formatting-libraries/json-kutuphanesi), [Restful](https://docs.znframework.com/web-services/restful-kutuphanesi)
