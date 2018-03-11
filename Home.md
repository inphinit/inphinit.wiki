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
