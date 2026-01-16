> **Note:** This documentation covers Inphinit 1.0. For the 2.1 documentation, visit: 

For use first put [`Inphinit\Experimental\Http\Redirect`](http://inphinit.github.io/api/Inphinit/Experimental/Http/Redirect.html) in your file, like this:

```php
<?php
use Inphinit\Experimental\Http\Redirect;
```

## Redirect to path in application

If your application is "virtual server" root, when access `http://localhost/` will be redirected to `http://localhost:9000/baz`:

```php
<?php
use Inphinit\Routing\Route;
use Inphinit\Experimental\Http\Redirect;

Route::set('GET', '/', function () {
    Redirect::to('baz'); //Will redirect to http://localhost/baz

    return 'Hello, world'; //will processed
});
```

If your route is `/user/` and access `http://localhost/user/`

```php
<?php
use Inphinit\Routing\Route;
use Inphinit\Experimental\Http\Redirect;

Route::set('GET', '/user/', function () {
    Redirect::to('baz'); //Will redirect to http://localhost/user/baz

    return 'Hello, world'; //will processed
});
```

If your route is `/user/` and add prefix `/` will be redirected to `http://localhost/baz`:

```php
<?php
use Inphinit\Routing\Route;
use Inphinit\Experimental\Http\Redirect;

Route::set('GET', '/user/', function () {
    Redirect::to('/baz'); //Will redirect to http://localhost/baz

    return 'Hello, world'; //will processed
});
```

If your application is **not** root, for example `http://localhost/mysite/` will be redirected to `http://localhost/mysite/baz`:

```php
<?php
use Inphinit\Routing\Route;
use Inphinit\Experimental\Http\Redirect;

Route::set('GET', '/', function () {
    Redirect::to('baz'); //Will redirect to http://localhost/mysite/baz

    return 'Hello, world'; //will processed
});
```

If your route is `/user/` and access `http://localhost/mysite/user/` will be redirected to `http://localhost/mysite/user/baz`:

```php
<?php
use Inphinit\Routing\Route;
use Inphinit\Experimental\Http\Redirect;

Route::set('GET', '/user/', function () {
    Redirect::to('baz'); //Will redirect to http://localhost/mysite/user/baz

    return 'Hello, world'; //will processed
});
```

If your access `http://localhost/mysite/user` in redirect will be redirected to `http://localhost/mysite/foo`:

```php
<?php
use Inphinit\Routing\Route;
use Inphinit\Experimental\Http\Redirect;

Route::set('GET', '/user/', function () {
    Redirect::to('/foo'); //Will be redirect to http://localhost/mysite/foo

    return 'Hello, world'; //will be processed
});
```

> Note that it does not redirect out of the application path

## Only redirect

For stop application use [`Inphinit\Experimental\Http\Redirect::only`](http://inphinit.github.io/api/Inphinit/Experimental/Http/Redirect.html#method_only) method:

```php
<?php
use Inphinit\Routing\Route;
use Inphinit\Experimental\Http\Redirect;

Route::set('GET', '/', function () {
    Redirect::only('baz'); //Will be redirect to http://localhost/baz

    custom_function(); //Will NOT be processed

    return 'Hello, world'; //Will NOT be processed
});
```

## Redirect to Controller

If a controller is setted to route you can redirect using [`Inphinit\Experimental\Http\Redirect::action`](http://inphinit.github.io/api/Inphinit/Experimental/Http/Redirect.html#method_action) method, for example if access `http://localhost/test-redirect` will be redirected to `http://localhost/foo/bar/baz`:

```php
<?php
use Inphinit\Routing\Route;
use Inphinit\Experimental\Routing\Redirector;

Route::set('GET', '/foo/bar/baz', 'MyController:action');

Route::set('GET', '/test-redirect', function () {
    Redirector::action('MyController:action'); // Will redirect to http://localhost/foo/bar/baz
});
```

Redirect to regex route passing arguments:

```php
Route::set('GET, '/user/{:[\w\-]+:}/{:\d+:}', 'MyController:action');

//If access http://localhost/test-redirect-1
Route::set('GET', '/test-redirect-1', function () {

    // Will redirect to http://localhost/user/mary/1001
    Redirector::action('MyController:action', array( 'mary', '1001' ));
});

//If access http://localhost/test-redirect-2
Route::set('GET', '/test-redirect-2', function () {

    // Will redirect to http://localhost/user/john/1002
    Redirector::action('MyController:action', array( 'john', '1002' ));
});
```

## Redirect to a defined route

```php
<?php
use Inphinit\Routing\Route;
use Inphinit\Experimental\Routing\Redirector;

Route::set('GET', '/foo', 'MyController:action1');
Route::set('GET', '/bar', 'MyController:action2');

Route::set('GET', '/redirect-1', function () {
    Redirector::route('/foo'); //redirect to http://localhost/foo
});

Route::set('GET', '/redirect-2', function () {
    Redirector::route('/bar'); //redirect to http://localhost/bar
});

Route::set('GET', '/redirect-3', function () {
    Redirector::route('/baz'); //Emit an Exception because this route is not defined
});
```
