> **Nota:** Algumas páginas ainda não puderam ser traduzidas completamente, mas você pode colaborar clicando no botão <kbd>Edit</kbd> que fica na parte superior

The structure of the folders within the project is something like:

```
├───index.php
└───system
    ├───application
    │   ├───Config
    │   ├───Controller
    │   ├───Model
    │   └───View
    ├───boot
    └───vendor
```

- index.php contains global constants for setup `start.php`
- `system` folder contains all application structure
- `application` folder contains
- `Config` folder contains your configuration files, you can use `Inphinit\App::config` for load variables
- `Model` folder contains your Models, you need use `namespace Model;`. Although the inphinit does not have its own ORM yet it is possible to use other ORMs installing via composer.
- `View` folder contains your Views, for use a View you can call method `Inphinit\View::render(...);`
- `boot` folder contains:
   - `importpackages.php` used for import packages from composer
   - `namespaces.php` store packages path after perform `importpackages.php`, you can edit this file if not using composer
   - `server.php` used by `server.bat` or `server.sh`
   - `start.php` used by index.php for configure and initiate the framework
- `vendor` folder contains composer-autoload and packages installed using composer or manually (see `namespaces.php`)