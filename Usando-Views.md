> **Nota:** Algumas páginas ainda não puderam ser traduzidas completamente, mas você pode colaborar clicando no botão <kbd>Edit</kbd> que fica na parte superior

For use first put `Inphinit\View` in your controller (or other script), like this:

```php
<?php
use Inphinit\View;
```

## Simple usage:

A simple example:

```php
View::render('foo'); //register ./system/application/View/foo.php
```

> Note: the Views render after `App::exec();` (see `./system/boot/start.php`)

You can use multiple views, example:

```php
<?php
namespace Controller;

use Inphinit\View;

class Foo
{
    public function about()
    {
        View::render('components.header'); //register ./system/application/View/components/header.php
        View::render('pages.about');       //register ./system/application/View/pages/about.php
        View::render('components.footer'); //register ./system/application/View/components/footer.php
    }
}
```

## Force render

You can use `View::forceRender()` before if needs force render Views, example:

```php
View::forceRender();
View::render('foo');
```

This makes Views are rendered before `App::exec();`, use only if necessary.

## Passing variables

You can send variables to View using this way:

```php
View::render('foo', array(
    'title' => 'example',
    'foo' => 'foo foo foo',
    'bar' => 'bar bar bar',
    'baz' => 10001
));
```

For get variables in `./system/application/View/foo.php` use:

```php
<!DOCTYPE html>
<html>
<head>
    <title><?php echo $title; ?></title>
</head>
<body>
    <p>$foo: <?php echo $foo; ?></p>
    <p>$bar: <?php echo $bar; ?></p>
    <p>$baz: <?php echo $baz; ?></p>
</body>
</html>
```

If you using PHP 5.4+ or enable short tags in php.ini (`short_open_tag=On`) you can use:

```php
<!DOCTYPE html>
<html>
<head>
    <title><?=$title?></title>
</head>
<body>
    <p>$foo: <?=$foo?></p>
    <p>$bar: <?=$bar?></p>
    <p>$baz: <?=$baz?></p>
</body>
</html>
```

#Render View inside another View

You can include View inside another View using like this:

```php
<!DOCTYPE html>
<html>
<head>
    <title><?php echo $title; ?></title>
</head>
<body>
    <?php
    //Render view ./system/application/View/components/header.php
    View::render('components.header');
    ?>

    <p>$foo: <?php echo $foo; ?></p>
    <p>$bar: <?php echo $bar; ?></p>
    <p>$baz: <?php echo $baz; ?></p>

    <?php
    //Render view ./system/application/View/components/footer.php
    View::render('components.footer');
    ?>
</body>
</html>
```

> Views called within by other views are rendered at the same time as the main view