> **Nota:** Esta documentação abrange o Inphinit 1.0. Para a documentação da versão 2.1, visite: https://inphinit.github.io/pt/docs/experimental/http-cache.html

Para melhorar a performance você pode optar criar cache das respostas HTTP

```php
<?php
use Inphinit\Cache;
use Inphinit\Routing\Route;

Route::set('ANY', '/', function () {
    $cache = new Cache;

    if ($cache->cached()) {
        return;
    }

    return str_repeat('Hello, world! ', 1000);
});
```

Criar cache de uma action em um Controller:

```php
<?php
namespace Controller;

use Inphinit\Cache;
use Inphinit\Viewing\View;

class MeuController
{
    public function metodo()
    {
        $cache = new Cache;

        if ($cache->cached()) {
            return;
        }

        View::render('home', array(
            'intro' => str_repeat('Hello, world! ', 1000)
        ));
    }
}
```

Criar cache de um Controller inteiro:

```php
<?php
namespace Controller;

use Inphinit\Viewing\View;

class MeuController extends \Inphinit\Cache
{
    public function __construct()
    {
        if ($this->cached()) {
            exit;
        }
    }

    public function index()
    {
        View::render('inicial', array(
            'intro' => str_repeat('Olá mundo! ', 1000)
        ));
    }

    public function sobre()
    {
        View::render('sobre');
    }

    public function buscador()
    {
        View::render('buscador');
    }
}
```

Configurando cache:

```php
<?php
namespace Controller;

class MeuController extends \Inphinit\Cache
{
    public function __construct()
    {
        parent::__construct(1800, 0, 'site'); //Configura

        if ($this->cached()) {
            exit;
        }
    }

    ...
}
```
