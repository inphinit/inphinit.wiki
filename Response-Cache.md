> **Note:** This documentation covers Inphinit 1.0. For the 2.1 documentation, visit: https://inphinit.github.io/en/docs/experimental/http-cache.html

For improve performance you can create from HTTP responses

```php
<?php
use Inphinit\Cache;
use Inphinit\Routing\Route;

Route::set('ANY', '/', function () {
    $cache = new Cache;

    if ($cache->cached()) {
        return;
    }

    return str_repeat('Hello, world! ', 1000);
});
```

Cache a Controller:

```php
<?php
namespace Controller;

use Inphinit\Cache;
use Inphinit\Viewing\View;

class MyController
{
    public function index()
    {
        $cache = new Cache;

        if ($cache->cached()) {
            return;
        }

        View::render('home', array(
            'intro' => str_repeat('Hello, world! ', 1000)
        ));
    }
}
```

Cache entire Controller:

```php
<?php
namespace Controller;

use Inphinit\Viewing\View;

class MyController extends \Inphinit\Cache
{
    public function __construct()
    {
        if ($this->cached()) {
            exit;
        }
    }

    public function index()
    {
        View::render('home', array(
            'intro' => str_repeat('Hello, world! ', 1000)
        ));
    }

    public function about()
    {
        View::render('about');
    }

    public function search()
    {
        View::render('search');
    }
}
```

Configure cache:

```php
<?php
namespace Controller;

class MyController extends \Inphinit\Cache
{
    public function __construct()
    {
        parent::__construct(1800, 0, 'site'); //configure

        if ($this->cached()) {
            exit;
        }
    }

    ...
}
```
