# Template Wizard and Masterpage

- [Printing](#printing)
- [Conditions and Loops](#conditions-and-loops)
- [Shared Page Layout](#shared-page-layout)
- [Using It in JavaScript](#using-it-in-javascript)

You can use the following short syntax in views whose names end with `.wizard.php`.

## Printing <a name="printing"></a>

| Syntax | Result |
|---|---|
| `{{ $name }}` | Prints the value as it is |
| `{{{ $name }}}` | Prints the value with HTML characters escaped |
| `@$name:` | Same as `{{ $name }}` |
| `{[ $total = 5; ]}` | Runs PHP code without printing |
| `{-- note --}` | Comment |

> **Warning**
> Always print text written by a user with three braces: `{{{ $comment }}}`. Two braces print any HTML and JavaScript inside the text as it is.

## Conditions and Loops <a name="conditions-and-loops"></a>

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
        Masterpage::title('Team');

        View::people(['Emma' => 'Design', 'John' => 'Software'])
            ->guests([]);
    }
}
```

```shell
Projects/Frontend/Views/Team/main.wizard.php
```

```html
@if( count($people) > 1 )
    <p>We are {{ count($people) }} people.</p>
@else
    <p>I am alone.</p>
@endif

@foreach( $people as $name => $job )
    <p>{{{ $name }}} - {{{ $job }}}</p>
@endforeach

@forelse( $guests as $guest )
    <p>{{{ $guest }}}</p>
@empty
    <p>No guests.</p>
@endforelse

@view('Team/note')
```

Use `@view()` to include a view in another view:

```shell
Projects/Frontend/Views/Team/note.wizard.php
```

```html
<small>This part came from a separate file.</small>
```

## Shared Page Layout <a name="shared-page-layout"></a>

Write the parts that repeat on every page, such as the header and footer, once in `Views/Sections/body.wizard.php`. The content of the current page replaces `@view`.

```shell
Projects/Frontend/Views/Sections/body.wizard.php
```

```html
<header>Example Site</header>

<main>
@view
</main>

<footer>Footer</footer>
```

The page title and meta tags are set in the controller:

```php
Masterpage::title('Products');
Masterpage::meta(['name:description' => 'Our product list']);
```

Add the CSS and JS files that belong in `<head>` to `Views/Sections/head.wizard.php`.

## Using It in JavaScript <a name="using-it-in-javascript"></a>

To pass a PHP value to JavaScript:

```html
<script>
var saveUrl = "{{ URL::site('Team/save') }}";
</script>
```

The `{{ }}` syntax of libraries such as Vue conflicts with the wizard. Write `[{ message }]` for them, and the page will contain `{{ message }}`.

More details (in Turkish): [Template Wizard](https://docs.znframework.com/frontend-design/sablon-sihirbazi), [Masterpage](https://docs.znframework.com/frontend-design/ustsayfa-kullanimi)
