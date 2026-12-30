# Console, Scheduled Tasks and Async

- [Built-in Commands](#built-in-commands)
- [Writing Your Own Command](#writing-your-own-command)
- [Scheduled Tasks](#scheduled-tasks)
- [Asynchronous Processes](#asynchronous-processes)

## Built-in Commands <a name="built-in-commands"></a>

Run the commands in the root directory of the project.

| Command | What it does |
|---|---|
| `php zerocore create-controller Orders` | Creates a controller |
| `php zerocore create-grand-model Orders` | Creates a model |
| `php zerocore create-migration Orders` | Creates a migration file |
| `php zerocore generate-project-key` | Generates a key for the project |
| `php zerocore clean-cache` | Clears the cache |
| `php zerocore upgrade` | Updates ZN |
| `php zerocore undo-upgrade` | Reverts the last update |

For a project other than `Frontend`, add the project name:

```shell
php zerocore project-name Backend create-controller Orders
```

## Writing Your Own Command <a name="writing-your-own-command"></a>

```shell
Projects/Frontend/Commands/Report.php
```

```php
<?php namespace Project\Commands;

use DB, File, Async;

class Report extends Command
{
    public function daily()
    {
        File::write(FILES_DIR . 'report.txt', 'Number of products: ' . DB::get('products')->totalRows());
    }

    public function background($procId)
    {
        Async::process($procId, function($data)
        {
            File::write(FILES_DIR . $data['file'], 'Prepared in the background.');

        }, true);
    }
}
```

```shell
php zerocore Report:daily
```

> **Warning**
> `Controllers/Initialize.php` does not run for commands. If you need a setting made there, make it in the command too.

## Scheduled Tasks <a name="scheduled-tasks"></a>

This works on Linux servers with crontab installed. Run the following code only once.

```php
Crontab::daily()->command('Report:daily');                          # every day
Crontab::day('monday')->clock('10:30')->command('Report:daily');    # Monday 10:30
Crontab::perminute(5)->command('Report:daily');                     # every 5 minutes
```

```php
echo Crontab::list();    # lists the tasks with their numbers
Crontab::remove(1);      # deletes task number 1
```

On a Windows server, run the same command with Task Scheduler:

```shell
php zerocore Report:daily
```

## Asynchronous Processes <a name="asynchronous-processes"></a>

This moves a long job to the background so that the user does not wait. First make sure the PHP path is correct in `Projects/Frontend/Config/Services.php`:

```php
'processor' =>
[
    'driver' => 'exec',
    'path'   => '/usr/bin/php'      # Windows: C:/xampp/php/php.exe
],
```

Start it from the controller:

```php
$procId = Async::run('Report:background', ['file' => 'result.txt']);
```

Check whether it has finished:

```php
if( Async::isFinish($procId) )
{
    output( Async::getError($procId) );   # empty if there is no error
}
```

In the command, write your code inside `Async::process()`, as in the `background()` method above. The data you send arrives in the `$data` array. The last parameter, `true`, saves any error that occurs.

More details (in Turkish): [Console Commands](https://docs.znframework.com/local-services/konsol-komutlari), [Crontab](https://docs.znframework.com/local-services/zamanlanmis-gorevler-kutuphanesi), [Asynchronous Processes](https://docs.znframework.com/local-services/asenkron-islemler)
