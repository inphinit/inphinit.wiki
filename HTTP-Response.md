For use first put `Inphinit\Response` in your file, like this:

```php
<?php
use Inphinit\Response;
```

Putting a header

```php
<?php
namespace Controller;

use Inphinit\Response;

class Examples
{
    public function foo()
    {
        Response::putHeader('X-Custom-Header: foo');

        return 'Foo';
    }
}
```

Putting multiple headers:

```php
public function foo()
{
    Response::putHeader('X-Custom-Header: foo');
    Response::putHeader('Content-type: text/html; charset=UTF-8');

    return 'Foo';
}
```

Remove a header:

```php
public function foo()
{
    $header = Response::putHeader('X-Custom-Header: foo');

    if (...condition...) {
        Response::remove($header);
    }

    return 'Foo';
}
```

The headers can be added before or after the views, since both are only executed after the `App::exec();` is called (see `boot/start.php`), example:

```php
public function foo()
{
    View::render('myview');
    Response::putHeader('X-Custom-Header: foo');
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
Response::putHeader('Content-type: text/xml');
```

Or simply:

```php
Response::type('text/xml');
```

With charset:

```php
Response::type('text/xml; charset=UTF-8');
```

## Force download response

For force download generate page you can use:

```php
Response::download('page.html');
```

In the first parameter you must define the name that you want the file to receive when it is downloaded