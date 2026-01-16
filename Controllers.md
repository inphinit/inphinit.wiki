> **Note:** This documentation covers Inphinit 1.0. For the 2.1 documentation, visit: https://inphinit.github.io/en/docs/controllers.html

In `./system/application/Controller/` folder you can create your controllers, any Controller require use `Controller` namespace, example `./system/application/Controller/Example.php`:

```php
<?php
namespace Controller;

class Examples
{
    public function foo()
    {
    }
}
```

## Sub-folders

If create the controller in a sub-folder you need adjust namespace, examples:

- If use a sub-folder `./system/application/Controller/Foo/Bar.php`:

  ```php
  <?php
  namespace Controller\Foo;

  class Bar
  {
  ```

- If use complex sub-folder `./system/application/Controller/Dashboard/Admin/User.php`:

  ```php
  <?php
  namespace Controller\Dashboard\Admin;

  class User
  {
  ```

## Using routes

Controllers uses `.` (dot) as `namespace` delimiters and `:` as method delimiter, for example, for include `./system/application/Controller/Example.php` in a route you can use like this in main.php:

```php
Route::set('GET', '/foo', 'Example:method'); //Controller path is case-sensitive
```

For include `./system/application/Controller/Foo/Bar.php` in a route you can use like this in main.php:

```php
Route::set('GET', '/foo', 'Foo.Bar:method'); //The folder separators on the controllers were dots in Route::set
```

For include `./system/application/Controller/Dashboard/Admin/User.php` in a route you can use like this in main.php:

```php
Route::set('GET', '/foo', 'Dashboard.Admin.User:method');
```

## Return data

In Controller you can use `return` for return output to HTTP Response, example:

In main.php

```php
Route::set('GET', '/foo', 'Example');
```

In Controller:

```php
<?php
namespace Controller;

class Examples
{
    public function foo()
    {
        return 'Hello, World!';
    }
}
```

When navigate to `http://example/foo` you gotcha:

> Hello, World!

You can register an View (`return` is not necessary):

```php
<?php
namespace Controller;

class Examples
{
    public function foo()
    {
        View::render('myview'); //register ./application/View/myview.php, note: this is case-sensitive
    }
}
```

> More details in [[Views]]

**Don't use** echo, example of a error:

```php
<?php
namespace Controller;

class Examples
{
    public function foo()
    {
        echo 'Welcome!';
    }
}
```

The Views and HTTP headers are performed after [`App::exec`](http://inphinit.github.io/api/Inphinit/App.html#method_exec) (see [`./system/boot/start.php`](https://github.com/inphinit/inphinit/blob/master/system/boot/start.php)), for use `echo`, `print`, `var_dump`, `print_r` you can use `ready` event, example:

This makes Views are rendered before , use only if necessary.

```php
<?php
namespace Controller;

use Inphinit\App;

class Examples
{
    public function foo()
    {
        App::on('ready', function () {
            echo 'Welcome!';
            print_r(array(1, 2, 3));
        });
    }
}
```
