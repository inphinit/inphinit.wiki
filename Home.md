<div style="text-align: center">

<strong>The fast and "sustainable" micro-framework</strong>
<br><br>

Infinite possibilities to use with other packages in an easy and simple way and still achieve a good performance
<br><br>
</div>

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

<div style="text-align: center">
[[Getting Started]] - [[Vamos começar|Instalação]]
</div>
