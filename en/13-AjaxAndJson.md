# Ajax and JSON

- [Example: Search While Typing](#example-search-while-typing)
- [Submitting a Form](#submitting-a-form)
- [JSON Operations](#json-operations)
- [Calling Another Service](#calling-another-service)

## Example: Search While Typing <a name="example-search-while-typing"></a>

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
> If the return type of the method is `void`, ZN accepts only Ajax requests. The method does not run when its address is typed in the browser.

```shell
Projects/Frontend/Views/Search/main.wizard.php
```

```html
<input type="text" id="word" placeholder="Search products">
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

If you do not use jQuery, add the header that marks the request as Ajax:

```html
<script>
fetch("{{ URL::site('Search/find') }}",
{
    method: 'POST',
    headers: { 'X-Requested-With': 'XMLHttpRequest' },
    body: new URLSearchParams({ word: 'pen' })
})
.then(response => response.json())
.then(products => console.log(products));
</script>
```

## Submitting a Form <a name="submitting-a-form"></a>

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

## JSON Operations <a name="json-operations"></a>

```php
Json::encode(['name' => 'Pen']);            # {"name":"Pen"}
Json::decodeArray('{"name":"Pen"}');        # ['name' => 'Pen']
Json::decodeObject('{"name":"Pen"}');       # as an object
Json::check('{"name":"Pen"}');              # is it valid: true
```

## Calling Another Service <a name="calling-another-service"></a>

```php
$result = Restful::get('https://api.example.com/products');

$result = Restful::postJson('https://api.example.com/products', ['name' => 'Pen']);
```

More details (in Turkish): [Ajax](https://docs.znframework.com/frontend-design/ajax-isleme), [Json](https://docs.znframework.com/data-formatting-libraries/json-kutuphanesi), [Restful](https://docs.znframework.com/web-services/restful-kutuphanesi)
