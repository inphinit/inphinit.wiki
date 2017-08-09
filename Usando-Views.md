> **Nota:** Algumas páginas ainda não puderam ser traduzidas completamente, mas você pode colaborar clicando no botão <kbd>Edit</kbd> que fica na parte superior

Para usar primeiro adicione `Inphinit\View` no seu Controller (ou outro script), por exemplo:

```php
<?php
use Inphinit\View;
```

## Exemplo simples:

Um simples exemplo:

```php
View::render('foo'); //registra o ./system/application/View/foo.php
```

> Note: as Views são renderizadas após o `App::exec();` ser executado (veja `./system/boot/start.php`)

Você pode definir múltiplas views, exemplo:

```php
<?php
namespace Controller;

use Inphinit\View;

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

Você pode usar `View::forceRender()` antes se você precisar forçar renderizar as Views, exemplo:

```php
View::forceRender();
View::render('foo');
```

Isto faz as Views são renderizados antes do `App::exec();`, use somente se necessário.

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
