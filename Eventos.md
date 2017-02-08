> **Nota:** Algumas páginas ainda não puderam ser traduzidas, mas você pode colaborar clicando no botão <kbd>Edit</kbd> que fica na parte superior

For use first put `Inphinit\App` in your file (main.php, controller, model, etc), like this:

```php
<?php
use Inphinit\App;
```

You can create a event like this:

```php
App::on('foobar', function() {
    //Something...
});
```

And for trigger:

```php
App::trigger('foobar');
```

## Native Events

Name           | Fired
---            | ---
`init`         |  When the `App::exec` is called (see [start.php](https://github.com/inphinit/inphinit/blob/master/system/boot/start.php)), it just does not run if there is an exception in `main.php` or` dev.php`
`changestatus` | The same as the event `init` and also when use `App::stop` or `Response::status` (see details is [[HTTP Response|HTTP Response#changing-http-status-code]])
`maintenance`  | When in maintenance mode
`ready`        | After the Controller has been executed without errors
`finish`       | When `App::exec` is finished
`error`        | When any error or exception occurs
`terminate`    | Whe script execution finishes or `exit()`, `die('')`, `App::stop` are called

## Examples using Events

- Capture errors:

  ```php
  use Inphinit\Storage;

  App::on('error', function($type, $message, $file, $line) {
      Storage::log('error.log', $message . ' - ' . $file . ':' . $line);
  });
  ```

- Testing memory usage when script execution finishes:

  ```php
  App::on('terminate', function($type, $message, $file, $line) {
      echo round(memory_get_peak_usage() / 1024, 2), 'Kb';
  });
  ```

- Custom page in maintenance mode:

  ```php
  use Inphinit\View;

  App::on('changestatus', function ($status, $msg) {
      if ($status === 503) {
          View::render('maintenancepage');
      }
  });
  ```
