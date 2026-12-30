# Sending E-mail

- [Settings](#settings)
- [Sending](#sending)
- [Sending With a Template](#sending-with-a-template)
- [If It Is Not Sent](#if-it-is-not-sent)

## Settings <a name="settings"></a>

Fill in the `email` section in `Projects/Frontend/Config/Services.php`:

```php
'smtp' =>
[
    'host'     => 'mail.example.com',
    'user'     => 'info@example.com',
    'password' => 'password',
    'port'     => 587,
    'encode'   => 'tls',
```

```php
'general' =>
[
    'senderMail' => 'info@example.com',
    'senderName' => 'Example Site',
```

## Sending <a name="sending"></a>

```php
Email::to('john@example.com', 'John')->send('Hello', '<b>Welcome</b>');
```

With a copy and an attachment:

```php
Email::to('john@example.com')
     ->cc('accounting@example.com')
     ->attachment(FILES_DIR . 'invoice.pdf')
     ->subject('Your invoice')
     ->message('Your invoice is attached.')
     ->send();
```

## Sending With a Template <a name="sending-with-a-template"></a>

Keep the text of long e-mails in a view.

```shell
Projects/Frontend/Views/Emails/welcome.wizard.php
```

```html
<h1>Welcome {{{ $name }}}</h1>
<p>Your account is ready.</p>
```

```php
$content = Import::usable()->view('Emails/welcome', ['name' => 'John']);

Email::to('john@example.com')->send('Welcome', $content);
```

## If It Is Not Sent <a name="if-it-is-not-sent"></a>

```php
if( ! Email::to('john@example.com')->send('Test', 'Test') )
{
    output( Email::error() );
}
```

The most common reasons are a wrong `port` and `encode` pair (`tls` for 587, `ssl` for 465), a server that blocks outgoing e-mail ports, and a sender address that is different from the SMTP user.

> **Note**
> Sending an e-mail can take a few seconds. Use an [asynchronous process](15-ConsoleCronAndAsync.md#asynchronous-processes) so that the user does not wait.

More details (in Turkish): [E-mail Library](https://docs.znframework.com/remote-services/mail-kutuphanesi)
