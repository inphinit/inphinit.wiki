> **Nota:** Esta documentação abrange o Inphinit 1.0. Para a documentação da versão 2.1, visite: https://inphinit.github.io/pt/docs/maintenance.html

Para ativar o modo de manutenção você pode definir o `'maintenance' => ` como `true` no arquivo `./system/application/Config/config.php`, exemplo:

```php
'appdata_expires' => 86400,
'development'     => false,
'maintenance'     => true
```

Isto irá desabilitar as rotas e o evento `ready` (veja [[Eventos]])

## Usando a class Maintenace

Para facilitar você pode criar uma Rota e usar a classe [`Inphinit\Experimental\Maintenance`](http://inphinit.github.io/api/Inphinit/Experimental/Maintenance.html)

> A classe [`Inphinit\Experimental\Maintenance`](http://inphinit.github.io/api/Inphinit/Experimental/Maintenance.html) é <kbd>Experimental</kbd>, mas o recurso de modo de manutenção não é experimental

Uso:

- `./system/main.php`

  ```php
  <?php

  use Inphinit\Route;

  //Navegue até http://localhost/[project_name]/maintenance-on para habilitar o modo de manutenção
  Route::set('GET', '/maintenance-on', 'MaintenanceExample:on');

  //Navegue até http://localhost/[project_name]/maintenance-off para desabilitar o modo de manutenção
  Route::set('GET', '/maintenance-off', 'MaintenanceExample:off');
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
          //Desabilita as Routes e o evento 'ready'
          Maintenance::down();

          return 'O modo de manutenção está ligado';
      }

      public function off()
      {
          //Habilita as Routes e o evento 'ready'
          Maintenance::up();

          return 'O modo de manutenção está desligado';
      }
  }
  ```

Para simplificar você pode usar [Closures](http://php.net/manual/en/class.closure.php), adicione isto no `./system/main.php`

```php
<?php
use Inphinit\Route;
use Inphinit\Experimental\Maintenance;

//Navegue até http://localhost/[project_name]/maintenance-on para habilitar o modo de manutenção
Route::set('GET', '/maintenance-on', function () {

    //Desabilita as Routes e o evento 'ready'
    Maintenance::down();

    return 'O modo de manutenção está ligado';
});

//Navegue até http://localhost/[project_name]/maintenance-off para desabilitar o modo de manutenção
Route::set('GET', '/maintenance-off', function () {

    //Habilita as Routes e o evento 'ready'
    Maintenance::up();

    return 'O modo de manutenção está desligado';
});
```
