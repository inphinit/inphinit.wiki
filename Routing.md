> **Note:** This documentation covers Inphinit 1.0. For the 2.1 documentation, visit: https://inphinit.github.io/en/docs/routing/

You can create routes, route groups or create routes by a Controller

## Basic usage

In `main.php` you can create your routes, example:

```php
<?php
use Inphinit\App;
use Inphinit\Routing\Route;

//Index route, allow any HTTP method
Route::set('ANY', '/', 'Home:index');

//Closure
Route::set('ANY', '/closure', function () {
    return 'Hello, World!';
});

//Closure and use
$data = 'Mary';

Route::set('ANY', '/closure-use', function () use ($data) {
    return 'Hello, ' . $data . '!';
});

//Regex route, navitate to http://[server]/user/mary or http://[server]/user/john
Route::set('ANY', '/user/{:[a-z0-9_.]+:}', 'Users.Profile:show');

Route::set('GET',  '/fooget',  'Foo:get');  //Allow only HTTP GET method
Route::set('POST', '/foopost', 'Foo:post'); //Allow only HTTP POST method
Route::set('PUT',  '/fooput',  'Foo:put');  //Allow only HTTP PUT method
Route::set('HEAD', '/foohead', 'Foo:head'); //Allow only HTTP HEAD method

//Allow GET and POST methods
Route::set(array('GET', 'POST'), '/foo', 'Foo:method');

//Allow GET, HEAD and POST methods
Route::set(array('GET', 'HEAD', 'POST'), '/foo', 'Foo:method');

// If using PHP 5.4+
Route::set(['GET', 'HEAD', 'POST'], '/foo', 'Foo:method');
```

> Read more about `{:<regex>:}` in [[Regular Expression]]

## Controllers

Controllers uses `.` (dot) as `namespace` delimiters and `:` as method delimiter, for example:

- Use `'Foo:get'` is equivalent to `\Controller\Foo::get();`
- Use `'Users.Profile:show'` is equivalent to `\Controller\Users\Profile::show();`
- Use `'Baz.Bar.Foo:foobar'` is equivalent to `\Controller\Baz\Bar\Foo::foobar();`

See more details in [[Controllers]]

## Group Routes

> This feature is <kbd>Experimental</kbd>

For use first put [`Inphinit\Experimental\Routing\Group`](http://inphinit.github.io/api/Inphinit/Experimental/Routing/Group.html) in main.php, like this:

```php
<?php
use Inphinit\App;
use Inphinit\Routing\Route;
use Inphinit\Experimental\Routing\Group;
```

### Creating a group route by path

All routes defined in a Group are relatives to path, example:

```php
Group::create()->path('/foo/bar/')->then(function () {
    Route::set('GET', '/',     'Foo:index'); // Navigate to http://example/foo/bar/
    Route::set('GET', '/abc',  'Foo:bar');   // Navigate to http://example/foo/bar/abc
    Route::set('GET', '/xyz/', 'Foo:baz');   // Navigate to http://example/foo/bar/xyz/
});
```

### Creating a group route by domain

All routes defined in a group are relatives to domain or sub-domain, example:

```php
// to domain www.example.com
Group::create()->domain('www.example.com')->then(function () {
    Route::set('GET', '/',     'Foo:index'); // Navigate to http://example.com/
    Route::set('GET', '/abc',  'Foo:bar');   // Navigate to http://example.com/abc
    Route::set('GET', '/xyz/', 'Foo:baz');   // Navigate to http://example.com/xyz/
});

// to sub-domain foo.example.com
Group::create()->domain('foo.example.com')->then(function () {
    Route::set('GET', '/',     'Foo:index'); // Navigate to http://foo.example.com/
    Route::set('GET', '/abc',  'Foo:bar');   // Navigate to http://foo.example.com/abc
    Route::set('GET', '/xyz/', 'Foo:baz');   // Navigate to http://foo.example.com/xyz/
});

// to another domain, eg. site2.com
Group::create()->domain('site2.com')->then(function () {
    Route::set('GET', '/',     'Foo:index'); // Navigate to http://site2.com/
    Route::set('GET', '/abc',  'Foo:bar');   // Navigate to http://site2.com/abc
    Route::set('GET', '/xyz/', 'Foo:baz');   // Navigate to http://site2.com/xyz/
});
```

Domain using regex:

```php
Group::create()->domain('{:[a-z0-9_\-]+:}.example.com')->then(function ($subdomain) {
    //$subdomain return foo if navigate to foo.example.com and obviously the domain exists
    //$subdomain return john if navigate to john.example.com
    Route::set('GET', '/', 'Foo:index');
});
```

### Creating a group with prefix in Controllers

This:

```php
Group::create()->prefixNS('Baz.Bar')->then(function () {
    Route::set('GET', '/',         'Foo:index');
    Route::set('GET', '/about',    'Foo:about');
    Route::set('GET', '/contact',  'Foo:contact');
    Route::set('GET', '/inphinit', 'Inphinit:index');

    Quick::create('MyClass')->prepare();
});
```

Equivalent to:

```php
Route::set('GET', '/',         'Baz.Bar.Foo:index');
Route::set('GET', '/about',    'Baz.Bar.Foo:about');
Route::set('GET', '/contact',  'Baz.Bar.Foo:contact');
Route::set('GET', '/inphinit', 'Baz.Bar.Inphinit:index');

Quick::create('Baz.Bar.MyClass')->prepare();
```

## Creating routes by a Controller

> This feature is <kbd>Experimental</kbd>

For use first put [`Inphinit\Experimental\Routing\Quick`](http://inphinit.github.io/api/Inphinit/Experimental/Routing/Quick.html) in main.php, like this:

```php
<?php
use Inphinit\App;
use Inphinit\Routing\Route;
use Inphinit\Experimental\Routing\Quick;
```

You can define methods in a Controller for create routes using [`Inphinit\Experimental\Quick`](http://inphinit.github.io/api/Inphinit/Experimental/Quick.html), for example:

```php
public function getIndex();  //Navigate using GET to http://example/
public function postIndex(); //Navigate using POST to http://example/
public function anyIndex();  //Navigate using any HTTP method to http://example/

public function anyFoo();    //Navigate using any HTTP method to http://example/foo
public function anyFooBar(); //Navigate using any HTTP method to http://example/foo-bar
public function anyFooBarBazXyz();  //Navigate using any HTTP method to http://example/foo-bar-baz-xyz
```

### Using Quick class

Create a Controller like this `application/Controller/MyClass.php`:

```php
<?php
namespace Controller;

class MyClass
{
    public function getIndex()
    {
        return 'Hello, World!';
    }

    public function getAbout()
    {
        return 'About!';
    }
}
```

And put this in your main.php:

```php
/*
 * Create this routes:
 * - http://example/
 * - http://example/about/
 */

Quick::create('MyClass')->prepare();
```

Other examples:

```php
/*
 * Create this routes (Quick::BOTH is default):
 * - http://example/
 * - http://example/about
 * - http://example/about/
 */
Quick::create('MyClass')->canonical(Quick::BOTH)->prepare();

/*
 * Create this routes:
 * - http://example/
 * - http://example/about/
 */
Quick::create('MyClass')->canonical(Quick::SLASH)->prepare();

/*
 * Create this routes:
 * - http://example/
 * - http://example/about
 */
Quick::create('MyClass')->canonical(Quick::NOSLASH)->prepare();

/*
 * Create this routes:
 * - http://example/foo/bar/baz/
 * - http://example/foo/bar/baz/about
 * - http://example/foo/bar/baz/about/
 */
Group::create()->path('/foo/bar/baz/')->then(function () {
    Quick::create('MyClass')->prepare();
});
```
