> **Nota:** Algumas páginas ainda não puderam ser traduzidas, mas você pode colaborar clicando no botão <kbd>Edit</kbd> que fica na parte superior

For active maintenance you can set `true` in `'maintenance' => ` on `./system/application/Config/config.php` file, example:

```php
'appdata_expires' => 86400,
'developer'       => false,
'maintenance'     => true
```

This will disable the routes and the `ready` event (see [[Events]])

## Using Maintenace class

For facilitate you can create a Route and use `Inphinit\Experimental\Maintenance` class

> The `Inphinit\Experimental\Maintenance` class is <kbd>Experimental</kbd>, but the maintenance mode is not experimental.

Usage:

- `./system/main.php`

  ```php
  <?php

  use Inphinit\Route;

  //Navigate to http://localhost/[project_name]/maintenance-on for enable maintenance mode
  Route::set('GET', '/maintenance-on', 'MaintenanceExample::on');

  //Navigate to http://localhost/[project_name]/maintenance-off for disable maintenance mode
  Route::set('GET', '/maintenance-off', 'MaintenanceExample::off');
  ```

- `./system/application/Controller/MaintenanceExample.php`

  ```php
  <?php
  namespace Controller;

  use Inphinit\App;
  use Inphinit\Experimental\Maintenance;

  class MaintenanceExample
  {
      public function on()
      {
          //Disabled Routes and 'ready' event
          Maintenance::down();

          return 'Maintenance is on';
      }

      public function off()
      {
          //enable Routes and 'ready' event
          Maintenance::up();

          return 'Maintenance is off';
      }
  }
  ```
