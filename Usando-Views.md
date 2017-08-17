> **Nota:** Algumas páginas ainda não puderam ser traduzidas completamente, mas você pode colaborar clicando no botão <kbd>Edit</kbd> que fica na parte superior

Para usar primeiro adicione [`Inphinit\Viewing\View`](http://inphinit.github.io/api/Inphinit/Viewing/View.html) no seu Controller (ou outro script), por exemplo:

```php
<?php
use Inphinit\Viewing\View;
```

## Exemplo simples:

Um simples exemplo:

```php
View::render('foo'); //registra o ./system/application/View/foo.php
```

> Note: as Views são renderizadas após o [`App::exec`](http://inphinit.github.io/api/Inphinit/App.html#method_exec) ser executado (veja [`./system/boot/start.php`](https://github.com/inphinit/inphinit/blob/master/system/boot/start.php))

Você pode definir múltiplas views, exemplo:

```php
<?php
namespace Controller;

use Inphinit\Viewing\View;

class Foo
{
    public function about()
    {
        View::render('components.header'); //registra o ./system/application/View/components/header.php
        View::render('pages.about');       //registra o ./system/application/View/pages/about.php
        View::render('components.footer'); //registra o ./system/application/View/components/footer.php
    }
}
```

## Força a renderização

Você pode usar [`View::forceRender()`](http://inphinit.github.io/api/Inphinit/View.html#method_forceRender) antes se você precisar forçar renderizar as Views, exemplo:

```php
View::forceRender();
View::render('foo');
```

Isto faz as Views são renderizados antes do [`App::exec`](http://inphinit.github.io/api/Inphinit/App.html#method_exec), use somente se necessário.

## Passando as variáveis

Você pode enviar as variáveis para o View usando este caminho:

```php
View::render('foo', array(
    'titulo' => 'exemplo',
    'foo' => 'foo foo foo',
    'bar' => 'bar bar bar',
    'baz' => 10001
));
```

Para usar as variáveis no `./system/application/View/foo.php` faça assim:

```php
<!DOCTYPE html>
<html>
<head>
    <title><?php echo $titulo; ?></title>
</head>
<body>
    <p>$foo: <?php echo $foo; ?></p>
    <p>$bar: <?php echo $bar; ?></p>
    <p>$baz: <?php echo $baz; ?></p>
</body>
</html>
```

Se você estiver usando o PHP 5.4+ or `short_open_tag=On` você poderá usar algo como:

```php
<!DOCTYPE html>
<html>
<head>
    <title><?=$titulo?></title>
</head>
<body>
    <p>$foo: <?=$foo?></p>
    <p>$bar: <?=$bar?></p>
    <p>$baz: <?=$baz?></p>
</body>
</html>
```

## Renderizar uma View dentro de outra

Você pode incluir uma View dentro de outra View usando algo como:

```php
<!DOCTYPE html>
<html>
<head>
    <title><?php echo $titulo; ?></title>
</head>
<body>
    <?php
    //Renderiza a view ./system/application/View/components/header.php
    View::render('components.header');
    ?>

    <p>$foo: <?php echo $foo; ?></p>
    <p>$bar: <?php echo $bar; ?></p>
    <p>$baz: <?php echo $baz; ?></p>

    <?php
    //Renderiza a view ./system/application/View/components/footer.php
    View::render('components.footer');
    ?>
</body>
</html>
```

> Views chamdas por outras Views são renderizados no mesmo tempo que é chamado que a view principal

## Compartilha variáveis nas Views

Para compartilhar dados em todas Views use a função [`View::data($key, $value)`](http://inphinit.github.io/api/Inphinit/View.html#method_data), por exemplo:

```php
<?php

use Inphinit\Viewing\View;

View::data('foo', 1);
View::data('bar', 2);
View::data('baz', 3);

Route::set('GET', '/', function () {
    View::render('header');

    View::render('home', array(
        'text' => 'Olá, mundo!'
    ));

    View::render('footer');
});

Route::set('GET', '/about', function () {
    View::render('header');

    View::render('home', array(
        'text' => 'About us!'
    ));

    View::render('footer');
});
```

No `./system/application/View/header.php` adicione isto:

```php
<?php
var_dump('header', $foo, $bar, $baz);
```

No `./system/application/View/footer.php` adicione isto:

```php
<?php
var_dump('footer', $foo, $bar, $baz);
```

No `./system/application/View/home.php` adicione isto:

```php
<?php
var_dump('home', $foo, $bar, $baz, $text);
```

No `./system/application/View/about.php` adicione isto:

```php
<?php
var_dump('about', $foo, $bar, $baz, $text);
```

Quando navegar na url `http://localhost/` irá ser retornado isto:

```
string(6) "header"
string(8) "foo data"
string(8) "bar data"
string(8) "baz data"

string(4) "home"
string(8) "foo data"
string(8) "bar data"
string(8) "baz data"
string(13) "Olá, mundo!"

string(6) "footer"
string(8) "foo data"
string(8) "bar data"
string(8) "baz data"
```

Quando navegar na url `http://localhost/about` irá ser retornado isto:

```
string(6) "header"
string(8) "foo data"
string(8) "bar data"
string(8) "baz data"

string(5) "about"
string(8) "foo data"
string(8) "bar data"
string(8) "baz data"
string(11) "Sobre nós!"

string(6) "footer"
string(8) "foo data"
string(8) "bar data"
string(8) "baz data"
```
