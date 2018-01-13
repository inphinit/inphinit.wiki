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

Each method will generate the following routes:

Verb      | Route path        | Controller method
---       | ---               | ---
GET       | `/`               | `public function index()`
GET       | `/create`         | `public function create()`
POST      | `/`               | `public function store()`
GET       | `/{:[^/]+:}`      | `public function show($name)`
GET       | `/{:[^/]+:}/edit` | `public function edit($name)`
PUT/PATCH | `/{:[^/]+:}`      | `public function update($name)`
DELETE    | `/{:[^/]+:}`      | `public function destrory($name)`

Para criar uma sub-caminho você pode usar o [`Group`](http://inphinit.github.io/api/Inphinit/Experimental/Routing/Group.html):

```php
<?php
use Inphinit\Experimental\Routing\Rest;
use Inphinit\Experimental\Routing\Group;

Group::create()->path('/api/')->then(function () {
    Rest::create('MeuRest');
});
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

Alterando o charset:

```php
<?php
use Inphinit\Experimental\Routing\Rest;

$rest = new Rest('MeuRest');
$rest->type('text/xml', 'iso-8859-1');
$rest->prepare();
```
