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

For create a sub-path you can use [`Group`](http://inphinit.github.io/api/Inphinit/Experimental/Routing/Group.html) class, example:

```php
<?php
use Inphinit\Experimental\Routing\Rest;
use Inphinit\Experimental\Routing\Group;

Group::create()->path('/api/')->then(function () {
    Rest::create('MyRest');
});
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

Change charset:

```php
<?php
use Inphinit\Experimental\Routing\Rest;

$rest = new Rest('MyRest');
$rest->type('text/xml', 'iso-8859-1');
$rest->prepare();
```
