> **Note:** This documentation covers Inphinit 1.0. For the 2.1 documentation, visit: https://inphinit.github.io/en/docs/events.html

For use first put [`Inphinit\App`](http://inphinit.github.io/api/Inphinit/App.html) in your file (main.php, controller, model, etc), like this:

```php
<?php
use Inphinit\App;
```

You can create a event like this:

```php
App::on('foobar', function () {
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
`init`         |  When the [`App::exec`](http://inphinit.github.io/api/Inphinit/App.html#method_exec) is called (see [start.php](https://github.com/inphinit/inphinit/blob/master/system/boot/start.php)), it just does not run if there is an exception in `main.php` or `dev.php`
`changestatus` | The same as the event `init` and also when use [`App::stop`](http://inphinit.github.io/api/Inphinit/App.html#method_stop) or [`Response::status`](http://inphinit.github.io/api/Inphinit/Http/Response.html#method_status) (see details is [[HTTP Response#changing-http-status-code]])
`maintenance`  | When in maintenance mode
`ready`        | After the Controller has been executed without errors
`finish`       | When [`App::exec`](http://inphinit.github.io/api/Inphinit/App.html#method_exec) is finished
`error`        | When any error or exception occurs
`terminate`    | When script execution finishes or `exit()`, `die('')`, [`App::stop`](http://inphinit.github.io/api/Inphinit/App.html#method_stop) are called

## Examples using Events

- Capture errors:

  ```php
  use Inphinit\Storage;

  App::on('error', function ($type, $message, $file, $line) {
      Storage::log('error.log', $message . ' - ' . $file . ':' . $line);
  });
  ```

- Testing memory usage when script execution finishes:

  ```php
  App::on('terminate', function ($type, $message, $file, $line) {
      echo round(memory_get_peak_usage() / 1024, 2), 'Kb';
  });
  ```

- Custom page in maintenance mode:

  ```php
  use Inphinit\Viewing\View;

  App::on('changestatus', function ($status, $msg) {
      if ($status === 503) {
          View::render('maintenancepage');
      }
  });
  ```
