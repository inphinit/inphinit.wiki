> **Note:** This documentation covers Inphinit 1.0. For the 2.1 documentation, visit: 

For use first put [`Inphinit\Http\Request`](http://inphinit.github.io/api/Inphinit/Http/Request.html) in your file, like this:

```php
<?php
use Inphinit\Http\Request;
```

## Getting HTTP path

Getting relative path

```php
<?php
namespace Controller;

use Inphinit\Http\Request;

class Examples
{
    public function foo()
    {
        return 'Current relative path: ' . Request::path();
    }
}
```

Getting relative path (current route)

```php
<?php
namespace Controller;

use Inphinit\Http\Request;

class Examples
{
    public function foo()
    {
        return 'Current relative path: ' . Request::path();
    }
}
```

Getting absolute path (full path from URL):

```php
public function foo()
{
    return 'Current relative path: ' . Request::path();
}
```

## Request headers

Getting specific header:

```php
public function foo()
{
    return 'Your browser accept this languages: ' . Request::header('accept-language');
}
```

Getting all headers:

```php
public function foo()
{
    App::on('ready', function () {
        $headers = Request::header();

        foreach($headers as $name => $value) {
            echo 'Name: ', $name, ' - Value: ', $value, '<br>', EOL;
        }
    });
}
```

## Check HTTP

Check HTTP method:

```php
public function foo()
{
    if (Request::is('post')) {
        return 'You using POST';
    }

    return 'You is not using POST';
}
```

Variations:

```php
Request::is('post');
Request::is('get');
Request::is('put');
Request::is('head');
Request::is('options');
```

Check if using Ajax/Xhr (requires setting the `X-Requested-With` header in `XmlHttpRequest` in front-end)

```php
public function foo()
{
    if (Request::is('xhr')) {
        //Something...
    }
```

Check if using Pjax (requires setting the `X-Pjax` header in `XmlHttpRequest` in front-end)

```php
public function foo()
{
    if (Request::is('pjax')) {
        //Something...
    }
```

Check if page using HTTPS:

```php
public function foo()
{
    if (Request::is('secure')) {
        //Something...
    }
```

## HTTP Querystring

Get querystring, is equivalent to `$_SERVER['QUERY_STRING']`, but it avoids a problem with IIS.

```php
public function foo()
{
    return 'Querystring requested: ' . Request::query();
}
```

## Using $_GET

If call `http://example/bar?foo=123` returns `"123"`, if not defined return `false`

```php
var_dump(Request::get('foo')); //Equals to $_GET['foo']
```

You can custom fallback value, in a example, if `foo=` is not defined in URL returns a string with this content `alternative value`, example:

```php
var_dump(Request::get('foo', 'alternative value'));
```

For get value in a multi-dimensional `$_GET` you can use `dot` (like Xpath), if navigate to `http://example/?foo[a][b][c]=123` you can use:

```php
//Returns a string "123"
Request::get('foo.a.b.c');

/*
 * Returns a array like this:
 * array(
 *     'a' => array(
 *         'b' => array(
 *             'b' => 123
 *         )
 *     )
 * )
 */
Request::get('foo');
```

## Using $_POST

It is identical to the [`Inphinit\Http\Request::get`](http://inphinit.github.io/api/Inphinit/Http/Request.html#method_get), but return values from `$_POST`

```php
var_dump(Request::post('foo')); //Equals to $_POST['foo']
```

You can use `.` (dot) with multi-dimensional `$_POST` and alternative value

```php
Request::post('foo.a.b.c');
Request::post('bar', 'alternative value');
```

## Using $_COOKIE

It is identical to the [`Inphinit\Http\Request::get`](http://inphinit.github.io/api/Inphinit/Http/Request.html#method_get) and [`Inphinit\Http\Request::post`](http://inphinit.github.io/api/Inphinit/Http/Request.html#method_post), but return values from `$_COOKIE`

```php
var_dump(Request::cookie('foo')); //Equals to $_COOKIE['foo']
```

You can use `.` (dot) with multi-dimensional `$_COOKIE` and alternative value

```php
Request::cookie('foo.a.b.c');
Request::cookie('bar', 'alternative value');
```

# Using Raw POST data

Is equivalent to `$HTTP_RAW_POST_DATA` and `php://input`, return a file pointer resource or `false`, example coping contents to file:

```php
<?php
namespace Controller;

use Inphinit\Storage;
use Inphinit\Http\Request;

class Examples
{
    public function foo()
    {
        $handle = Request::raw();

        if ($handle && Storage::put('photos/1.jpg', $handle)) {
            return 'Success';
        }

        return 'Error';
    }
}
```

# Using $_FILES

For get files from request use:

```php
Request::file('foo'); //Get from <input type="file" name="foo">
Request::file('foo.a.b.c'); //Get from <input type="file[a][b][c]" name="foo">
```

This method has no alternative value, it always returns something such as:

```php
array(
    'tmp_name' => <file in server>,
    'name'     => <name defined in front-end>,
    'type'     => <type defined in front-end (not secure)>,
    'error'    => <error code from upload>,
    'size'     => <data size>
)
```
