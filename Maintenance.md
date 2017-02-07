For active maintenance you can set `'maintenance'` in `./system/application/Config/config.php`, but for facilitate you can create a Route and use `Inphinit\Experimental\Maintenance` class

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
