> **Note:** This documentation covers Inphinit 1.0. For the 2.1 documentation, visit: https://inphinit.github.io/en/docs/configurations.html

## Environment Configuration

All configuration files are saved in the `./system/application/Config/` folder, you can separate configuration files by folders. The main configuration file `./system/application/Config/config.php` contains settings for "debug mode", "maintenance mode" and time to expire files with the `Inphinit\Storage::autoclean()`.

By default the `./system/application/Config/config.php` file is automatically loaded and its settings are available in the `Inphinit\App::env()` method.

## Creating your own "settings"

Other files can be loaded using the `Inphinit\Experimental\Config` method, even `config.php`, you can use this class to read, change the value at runtime and even save the changed values to the file.

To try it out you can create a `./system/application/Config/foobar.php` file and put something like:

```php
<?php
return array(
    'foo' => array(
        'bar' => array(
            'baz' => 1000
        )
    )
);
```

To use it should look something like (can put inside a Controller or `main.php`, inside a method or not, depending on the need), a basic example:

```php
<?php
use Inphinit\App;
use Inphinit\Routing\Route;

use Inphinit\Experimental\Config;


Route::set('GET', '/test', function () {
    $config = Config::load('foobar'); // or $config = new Config('foobar');

    var_dump( $config->foo ); //Returns: array( bar => baz => 1000 )
});
```

Note that you can read it in two ways:

```php
var_dump( $config->foo );
```

or

```php
var_dump( $config->get('foo') );
```

To read a sub item you can use:

```php
var_dump( $config->foo['bar']['baz'] ); //Returns: 1000
```

Or simply use the path (separated by dots `.`):

```php
var_dump( $config->get('foo.bar.baz') ); //Returns: 1000
```

The advantage of the second way is that if the value does not exist it will **not** issue *Notice: Undefined index*, if you do not find the value it will return `NULL`, another advantage is that if it is not found you can set an alternative value, In PHP7 you could simply use:

```php
$config->get('foo.bar.baz') ?? 'valor alternativo';
```

But to maintain compatibility with PHP5 you can preferably use the second parameter, like this:

```php
$config->get('foo.bar.baz', 'valor alternativo');
```

## Setting values

At runtime you can set values like this:

```php
$config->set('foo.bar.baz', 5000);
```

Using it now will return `500`:

```php
var_dump( $config->get('foo.bar.baz') ); //Returns: 500
```

Doing so will return an array:

```php
var_dump( $config->get('foo.bar') ); //Returns: array( baz => 500 )
```

This will return a "dimension" above:

```php
var_dump( $config->get('foo') ); //Returns: array( bar => array( baz => 500 ) )
```

Note that these values will only be available at runtime and will not be saved to the file.

To set multiple values you can use:

```php
$config->set('foo', 5000);
$config->set('bar', 2000);
$config->set('baz', 2000);
```

Or:

```php
$config->set('foo', 5000)->set('bar', 2000)->set('baz', 2000);
```

Note that these values will only be available at runtime and will not be saved to the file.

## Resetting the values

After using set values you can reset them using the `Config :: reload ()` method

```php
$config = Config::load('foobar')->set('foo', 5000)->set('bar', 2000)->set('baz', 2000);

//... use the values here ...

//Reset the values
$config->reload();
```

## Saving settings

If you want to adjust a file in the `./system/application/Config/` folder you should use the `Inphinit\Experimental\Config::save()` method, for example:

```php
<?php
use Inphinit\App;
use Inphinit\Routing\Route;
use Inphinit\Experimental\Config;

Route::set('GET', '/test', function () {
    $config = Config::load('foobar');

    var_dump( $config->foo ); //Returns: array( bar => baz => 1000 )

    var_dump( $config->get('foo.bar.baz') ); //Returns: 1000

    $config->set('foo.bar.baz', 500);

    var_dump( $config->foo ); //Returns: array( bar => baz => 500 )

    var_dump( $config->get('foo.bar.baz') ); //Returns: 500

    $config->save(); //Salva as modificações feitas no arquivo
});
```

This method will return `false` if it fails to save the file.

## Iterating values from a configuration file

The `Inphinit\Experimental\Config` class is extended from the `IteratorAggregate` class and therefore in a file that has something like:

```php
<?php
return array(
    'foo' => 1000,
    'bar' => 5000,
    'baz' => -1,
    'boo' => 'teste'
);
```

Using like this:

```php
foreach (Config::load('foobar') as $key => $value) {
    echo "Key: $key - value: $value<br>";
}
```

Returns like it:

```
Key: foo - value: 1000
Key: bar - value: 5000
Key: baz - value: -1
Key: boo - value: teste
```

## Usage examples

Your settings can be used for various purposes, such as different databases, an example configuration already comes with inphinit, `./system/application/Config/mysqlconfig.php`, it is just an example:

```php
<?php
return array(
    'host' => 'localhost',
    'user' => 'root',
    'pass' => '',
    'db'   => 'database'
);
```

If you have more than one database on different hosts, or different configurations required to access it, you can create something like:

- `./system/application/Config/mysql_host1.php`
- `./system/application/Config/mysql_host2.php`
- `./system/application/Config/mysql_host3.php`

Or you can isolate in a folder:

- `./system/application/Config/database/mysql1.php`
- `./system/application/Config/database/mysql2.php`
- `./system/application/Config/database/mysql3.php`

To read the isolated files you can use it like this:

```php
$config = Config::load('database.mysql3'); //will read the ./system/application/Config/database/mysql3.php file
```
