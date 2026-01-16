> **Note:** This documentation covers Inphinit 1.0. For the 2.1 documentation, visit: https://inphinit.github.io/en/docs/

## The fast and "sustainable" PHP micro-framework

Infinite possibilities to use with other packages in an easy and simple way and still achieve a good performance

```php
<?php
use Inphinit\Routing\Route;

Route::set('ANY', '/', function () {
    return 'Hello, World!';
});

Route::set('GET', '/user/{:[\w\-]+:}', function ($name) {
    return 'Hello, ' . $name;
});
```

[[Getting Started]] - [[Vamos começar|Instalação]]
