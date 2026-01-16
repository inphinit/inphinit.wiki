> **Note:** This documentation covers Inphinit 1.0. For the 2.1 documentation, visit: 

For use first put [`Inphinit\Http\Response`](http://inphinit.github.io/api/Inphinit/Http/Response.html) in your file, like this:

```php
<?php
use Inphinit\Http\Response;
```

Putting a header

```php
<?php
namespace Controller;

use Inphinit\Http\Response;

class Examples
{
    public function foo()
    {
        Response::putHeader('X-Custom-Header', 'foo');

        return 'Foo';
    }
}
```

Putting multiple headers:

```php
public function foo()
{
    Response::putHeader('X-Custom-Header', 'foo');
    Response::putHeader('Content-Type', 'text/html; charset=UTF-8');

    return 'Foo';
}
```

Remove a header:

```php
public function foo()
{
    Response::putHeader('X-Custom-Header', 'foo');

    if (...condition...) {
        Response::remove('X-Custom-Header');
    }

    return 'Foo';
}
```

The headers can be added before or after the views, since both are only executed after the [`App::exec`](http://inphinit.github.io/api/Inphinit/App.html#method_exec) is called (see [`./system/boot/start.php`](https://github.com/inphinit/inphinit/blob/master/system/boot/start.php)), example:

```php
public function foo()
{
    View::render('myview');
    Response::putHeader('X-Custom-Header', 'foo');
}
```

## HTTP Cache

You can set HTTP Cache using `Response::cache(seconds)`:

```php
public function foo()
{
    Response::cache(3600); //One hour of cache
    View::render('myview');
}
```

Or prevent HTTP Cache:

```php
public function foo()
{
    Response::cache(0); //prevent cache
    View::render('myview');
}
```

## HTTP Content-Type

For set Content-Type header you can use:

```php
Response::putHeader('Content-Type', 'text/xml');
```

Or simply:

```php
Response::type('text/xml');
```

With charset:

```php
Response::type('text/xml; charset=UTF-8');
```

## Json response

```php
<?php
namespace Controller;

use Inphinit\Http\Response;

class Examples
{
    public function foo()
    {
        Response::type('application/json');

        return json_encode(array(
            'id' => 1,
            'foo' => 'bar'
        ));
    }
}
```

## Parse Array to Xml response
> This feature is <kbd>Experimental</kbd>

```php
<?php
namespace Controller;

use Inphinit\Http\Response;
use Inphinit\Experimental\Dom\Document;

class Examples
{
    public function foo()
    {
        Response::type('text/xml');

        $myarray = array(
            'root' => array(
                'id' => 1,
                'foo' => 'bar'
            )
        );

        $xml = new Document;
        $xml->fromArray($myarray);
        return $xml;
    }
}
```

## Force download response

For force download generate page you can use:

```php
Response::download('page.html');
```

In the first parameter you must define the name that you want the file to receive when it is downloaded

## Changing HTTP status code

You can change using [`Inphinit\Http\Response::status`](http://inphinit.github.io/api/Inphinit/Http/Response.html#method_status) method:

```php
Response::status(403);
```

You can use [`Inphinit\App::stop`](http://inphinit.github.io/api/Inphinit/App.html#method_stop) method example:

```php
<?php
namespace Controller;

use Inphinit\App;
use Inphinit\Http\Response;

class Examples
{
    public function foo()
    {
        App::stop(403);
        //What comes after "stop" will not run.

        Response::status(201); //Will not be run
        View::render('myview'); //Will not be run
        return 'Foo'; //Will not be run
    }
```

This method triggers `exit;`

# Event

The `Response::status(code)`, `Response::putHeader('...', ..., code);` and `App::stop(code)` triggers `changestatus` event, to intercept the event use:

```php
App::on('changestatus', function ($code, $msg) {
    //Something...
});
```
> More details is [[Events|Events#native-events]]
