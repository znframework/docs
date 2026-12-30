# Installation and Settings

- [Installation](#installation)
- [If Addresses Do Not Work](#if-addresses-do-not-work)
- [Most Used Settings](#most-used-settings)
- [Reading a Setting in Code](#reading-a-setting-in-code)

## Installation <a name="installation"></a>

**With Composer:**

```shell
composer create-project znframework/znframework project-name
```

**Without Composer:** Download the [Fullpack Edition](https://github.com/znframework/fullpack-edition) files and extract them to your web directory. All libraries are included.

If you see the welcome page when you open the project in your browser, the installation is complete.

```shell
localhost/project-name
```

## If Addresses Do Not Work <a name="if-addresses-do-not-work"></a>

If the home page opens but the other pages return 404, check two things in Apache:

- `mod_rewrite` must be enabled.
- The directory must have `AllowOverride All`.

If you get file write errors on a Linux server, the owner of the project directory must be the web server user.

```shell
chown -R www-data:www-data /var/www/html/project-name
```

## Most Used Settings <a name="most-used-settings"></a>

Setting files are in the `Projects/Frontend/Config/` directory.

| What do I want to do? | File | Key |
|---|---|---|
| Connect to the database | `Database.php` | `database` |
| Change the opening page | `Routing.php` | `openController` |
| Change the default language | `Project.php` | `language` |
| Change the time zone | `Project.php` | `timezone` |
| Hide errors | `Project.php` | `mode` |
| Set the e-mail server | `Services.php` | `email` |
| Define the user table | `Auth.php` | `matching` |

Before you publish the project, be sure to change these two settings in `Project.php`:

```php
'mode' => 'publication',
'key'  => 'a-long-text-that-only-you-know',
```

> **Warning**
> `key` is used to encode user passwords. If you change it after users have registered, their old passwords stop working.

## Reading a Setting in Code <a name="reading-a-setting-in-code"></a>

```php
Config::get('Project', 'language');           # en
Config::set('Project', 'language', 'tr');     # changes only for this request
```

More details (in Turkish): [Installation](https://docs.znframework.com/getting-started/kurulum-talimatlari), [Configuration](https://docs.znframework.com/the-basics/yapilandirmalar)
