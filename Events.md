#Events

There are 3 standard events: `init`, `changestatus`, `maintenance`, `ready`, `finish`, `error` and `terminate`.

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

# Examples

- Getting errors, create in main.php:

  ```php
  use Inphinit\Storage;

  App::on('error', function($type, $message, $file, $line) {
      Storage::log('error.log', $message . ' - ' . $file . ':' . $line);
  });
  ```

- Testing memory usage when script terminate:

  ```php
  use Inphinit\Storage;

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
