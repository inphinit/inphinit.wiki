> **Note:** This documentation covers Inphinit 1.0. For the 2.1 documentation, visit: https://inphinit.github.io/en/docs/routing/resource.html

Rest (Representational State Transfer) is one way of providing interoperability between computer systems on the Internet (wikipedia), you can create an REST using [`Route`](http://inphinit.github.io/api/Inphinit/Routing/Route.html) or can use [`Rest`](http://inphinit.github.io/api/Inphinit/Experimental/Routing/Rest.html) class.

For use first put this in main.php:

```php
<?php
use Inphinit\Experimental\Routing\Rest;
```

You can create a Controller using this methods:

```php
<?php
namespace Controller;

class MyRest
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

In `main.php` put this:

```php
Rest::create('MyRest');
```

Or:

```php
$rest = new Rest('MyRest');
$rest->prepare();
```

Each method will generate a route basead in controller name, in example `MyRest` will result in `/my-rest/` prefix:


Verb      | Route path        | Controller method
---       | ---               | ---
GET       | `/my-rest/`               | `public function index()`
GET       | `/my-rest/create`         | `public function create()`
POST      | `/my-rest/`               | `public function store()`
GET       | `/my-rest/{:[^/]+:}`      | `public function show($name)`
GET       | `/my-rest/{:[^/]+:}/edit` | `public function edit($name)`
PUT/PATCH | `/my-rest/{:[^/]+:}`      | `public function update($name)`
DELETE    | `/my-rest/{:[^/]+:}`      | `public function destrory($name)`



For replace the prefix in routes use `Rest::path()` method, example:

```php
<?php
use Inphinit\Experimental\Routing\Rest;

$rest = new Rest('MyRest');
$rest->path('api');
$rest->prepare();
```

Each method in group will generate the following routes:

Verb      | Route path          | Controller method
---       | ---                 | ---
GET       | `/api/`             | `public function index()`
GET       | `/api/create`       | `public function create()`
POST      | `/api/`             | `public function store()`
GET       | `/api/{:[^/]+:}`      | `public function show($name)`
GET       | `/api/{:[^/]+:}/edit` | `public function edit($name)`
PUT/PATCH | `/api/{:[^/]+:}`      | `public function update($name)`
DELETE    | `/api/{:[^/]+:}`      | `public function destrory($name)`

## REST Content-Type

By default Rest class use `application/json; charset=UTF-8` Content-Type, but you can change, example:

```php
<?php
use Inphinit\Experimental\Routing\Rest;

$rest = new Rest('MyRest');
$rest->type('text/xml'); // Default is UTF-8
$rest->prepare();
```

Changing charset to  `iso-8859-1` (resulting in `text/xml; charset=iso-8859-1`):

```php
<?php
use Inphinit\Experimental\Routing\Rest;

$rest = new Rest('MeuRest');
$rest->type('text/xml');
$rest->charset('iso-8859-1');
$rest->prepare();
```
