> **Nota:** Esta documentação abrange o Inphinit 1.0. Para a documentação da versão 2.1, visite: https://inphinit.github.io/pt/docs/routing/resource.html

Você pode criar um REST usando [`Route`](http://inphinit.github.io/api/Inphinit/Routing/Route.html) ou usar a classe [`Rest`](http://inphinit.github.io/api/Inphinit/Experimental/Routing/Rest.html) no main.php, por exemplo:

```php
<?php
use Inphinit\Experimental\Routing\Rest;
```

Você pode criar um Controller usando os seguintes métodos:

```php
<?php
namespace Controller;

class MeuRest
{
    public function index() {}
    public function create() {}
    public function store() {}
    public function show($name) {}
    public function edit($name) {}
    public function update($name) {}
    public function destrory($name) {}
}
```

Coloque no `main.php` isso:

```php
Rest::create('MeuRest');
```

Ou:

```php
$rest = new Rest('MeuRest');
$rest->prepare();
```

Cada método irá gerar uma rota como (baseado no nome do controler), no exemplo `MeuRest` irá resultar no prefixo da rota em `/meu-rest/`:

Verb      | Route path        | Controller method
---       | ---               | ---
GET       | `/meu-rest/`               | `public function index()`
GET       | `/meu-rest/create`         | `public function create()`
POST      | `/meu-rest/`               | `public function store()`
GET       | `/meu-rest/{:[^/]+:}`      | `public function show($name)`
GET       | `/meu-rest/{:[^/]+:}/edit` | `public function edit($name)`
PUT/PATCH | `/meu-rest/{:[^/]+:}`      | `public function update($name)`
DELETE    | `/meu-rest/{:[^/]+:}`      | `public function destrory($name)`

Para trocar o prefixo das rotas use o método `Rest::path()`, exemplo:

```php
<?php
use Inphinit\Experimental\Routing\Rest;

$rest = new Rest('MeuRest');
$rest->path('api');
$rest->prepare();
```

Cada método no grupo será gerado seguindo as rotas:

Verbo     | Caminho da Rota     | Métodos do Controller
---       | ---                 | ---
GET       | `/api/`             | `public function index()`
GET       | `/api/create`       | `public function create()`
POST      | `/api/`             | `public function store()`
GET       | `/api/{:[^/]+:}`      | `public function show($name)`
GET       | `/api/{:[^/]+:}/edit` | `public function edit($name)`
PUT/PATCH | `/api/{:[^/]+:}`      | `public function update($name)`
DELETE    | `/api/{:[^/]+:}`      | `public function destrory($name)`

## REST Content-Type

Por padrão a classe usa `application/json; charset=UTF-8`, mas você pode trocar, exemplo:

```php
<?php
use Inphinit\Experimental\Routing\Rest;

$rest = new Rest('MeuRest');
$rest->type('text/xml'); // Irá usar UTF-8
$rest->prepare();
```

Alterando o charset para `iso-8859-1` (resultando em `text/xml; charset=iso-8859-1`):

```php
<?php
use Inphinit\Experimental\Routing\Rest;

$rest = new Rest('MeuRest');
$rest->type('text/xml');
$rest->charset('iso-8859-1');
$rest->prepare();
```
