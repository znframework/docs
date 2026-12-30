# Forms, Validation and Security

- [Example: Contact Form](#example-contact-form)
- [Common Rules](#common-rules)
- [Checking Data Without a Form](#checking-data-without-a-form)
- [Reading Incoming Data](#reading-incoming-data)
- [Three Rules for Security](#three-rules-for-security)

## Example: Contact Form <a name="example-contact-form"></a>

```shell
Projects/Frontend/Views/Contact/main.wizard.php
```

```html
@if( $error )
    <div class="error">{{ $error }}</div>
@endif

@if( $success )
    <div class="success">We received your message.</div>
@endif

@Form::csrf()->open('contact')

    Name: @Form::postback()->text('name')
    E-mail: @Form::postback()->text('email')
    Message: @Form::postback()->textarea('message')

    @Form::submit('send', 'Send')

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
            Validation::validate('required')->value('Name')->rules('name');
            Validation::validate('required', 'email')->value('E-mail')->rules('email');
            Validation::validate('required')->compare(5, 500)->value('Message')->rules('message');

            if( ! $error = Validation::error('string') )
            {
                # Save it here: DB::insert('messages', [...])
                $success = true;
            }
        }

        View::error($error)->success($success);
    }
}
```

- `postback()` keeps what the user typed in the form when there is an error.
- `csrf()` adds a hidden key to the form, and `Security::validCSRFTokenKey()` checks it. Together they stop the form from being submitted from another site.
- `value('Name')` is the field name shown in the error message.

## Common Rules <a name="common-rules"></a>

| Syntax | Check |
|---|---|
| `validate('required')` | Must not be empty |
| `validate('email')` | Must be an e-mail address |
| `validate('numeric')` | Must be a number |
| `validate('url')` | Must be a URL |
| `compare(4, 16)` | Number of characters must be in this range |
| `matchPassword('again')` | Must be the same as the `again` field |

## Checking Data Without a Form <a name="checking-data-without-a-form"></a>

```php
Validator::email('john@example.com');  # true
Validator::numeric('12a');             # false
```

## Reading Incoming Data <a name="reading-incoming-data"></a>

```php
Post::name();      # the name field of the form
Post::all();       # the whole form
Get::page();       # the ?page= value in the address
```

## Three Rules for Security <a name="three-rules-for-security"></a>

1. Print text that comes from users with `{{{ }}}`.
2. Do not build queries by hand. Use `DB::where('name', $name)` instead of `DB::query("... '$name'")`.
3. Write `Form::csrf()` in every form that changes data and check it in the controller with `Security::validCSRFTokenKey()`. `csrf()` alone does not protect you.

More details (in Turkish): [Form Library](https://docs.znframework.com/frontend-design/form-kutuphanesi), [Validation](https://docs.znframework.com/frontend-design/validasyon-kutuphanesi), [Security](https://docs.znframework.com/cryptography-security/guvenlik-onlemleri)
