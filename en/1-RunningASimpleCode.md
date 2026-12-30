# Running a Simple Code

- [Introduction](#introduction)
- [PHP and HTML](#php-and-html)
    - [PHP](#php)
    - [HTML](#html)
    - [Access](#access)
    - [Create Another Page](#create-another-page)


## Introduction <a name="introduction"></a>

When ZN Framework runs for the first time, it welcomes you with the words of our great leader Atatürk: "Our true mentor in life is science." Creating and opening web pages is easy. Each page basically has two separate files, one for the PHP code and one for the HTML content. Below you can see where these files are placed and how they work together.


## PHP and HTML <a name="php-and-html"></a>

In short, PHP code is placed in controllers (Controllers) and HTML content in views (Views). Here is an example of each.

### PHP <a name="php"></a>

```shell
Projects/Frontend/Controllers/Home.php
```

```php
<?php namespace Project\Controllers;

class Home extends Controller
{
    public function main()
    {
        Masterpage::title('Home');
    }
}
```

### HTML <a name="html"></a>

```shell
Projects/Frontend/Views/Home/main.wizard.php
```

```html
<strong>Home Page</strong>
```
 
### Access <a name="access"></a>

When you open ZN Framework in the address bar, assuming it runs on localhost, the default opening controller is Home.php and the view it loads is Home/main.wizard.php.

To run the example above, type the following URL in the address bar.

```shell
localhost/
```

The URL that actually runs is this one.

```shell
localhost/Home/main
```

> **Note**
> You do not need to write `Home/main` in the address bar, because the Home controller and its `main` method are the defaults.

> **Warning**
> To connect a controller to a view, the view directory must have the name of the controller and the view file must have the name of the method.
> If the `main` method of the `Home` controller should load a view automatically, there must be a file such as `Views/Home/main.wizard.php`.
> As you can see, the relation is `Home::main -> Home/main.wizard.php`.

### Create Another Page <a name="create-another-page"></a>

This time let's create a controller named Contact and the view it loads.

```shell
Projects/Frontend/Controllers/Contact.php
```

```php
<?php namespace Project\Controllers;

class Contact extends Controller
{
    public function main()
    {
        Masterpage::title('Contact');
    }
}
```

```shell
Projects/Frontend/Views/Contact/main.wizard.php
```

```html
<strong>Contact Page</strong>
```

Use the following address to open it.

```shell
localhost/Contact
```

> **Note**
> You do not need to write <b>main</b> in the address bar, because it is the default opening method of a controller.

