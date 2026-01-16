> **Nota:** Esta documentação abrange o Inphinit 1.0. Para a documentação da versão 2.1, visite: https://inphinit.github.io/pt/docs/configurations.html

## Configuração do ambiente

Todos arquivos de configuração são salvos na pasta `./system/application/Config/`, você pode separar os arquivos de configuração por pastas. O arquivo principal de configuração `./system/application/Config/config.php`, nele contem os ajustes para o "modo de depuração", "modo de manutenção" e tempo para expirar arquivos com o método `Inphinit\Storage::autoclean()`.

Por padrão o arquivo `./system/application/Config/config.php` é carregado automaticamente e suas configurações ficam disponiveis no método `Inphinit\App::env()`.

## Criando suas proprias configurações

Outros arquivos podem ser carregados usando o método `Inphinit\Experimental\Config`, até mesmo o `config.php`, você pode usar esta classe para ler, mudar o valor em tempo de execução e até mesmo salvar o valores mudados no arquivo.

Para experimentar você pode criar um arquivo `./system/application/Config/foobar.php` e colocar nele algo como:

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

Para usar deve ficar algo como (pode colocar dentro de um Controller ou no `main.php`, dentro de um método ou não, depende da necessidade), um exemplo básico:

```php
<?php
use Inphinit\App;
use Inphinit\Routing\Route;

use Inphinit\Experimental\Config;


Route::set('GET', '/test', function () {
    $config = Config::load('foobar'); // ou $config = new Config('foobar');

    var_dump( $config->foo ); //Irá retornar: array( bar => baz => 1000 )
});
```

Note que você pode ler de duas formas:

```php
var_dump( $config->foo );
```

ou

```php
var_dump( $config->get('foo') );
```

Para ler um sub-item você pode usar:

```php
var_dump( $config->foo['bar']['baz'] ); //Irá retornar o valor 1000
```

Ou simplesmente usar o "path" (separado por pontos):

```php
var_dump( $config->get('foo.bar.baz') ); //Irá retornar o valor 1000
```

A vantagem da segunda maneira é que se o valor não existir ele **não** irá emitir *Notice:  Undefined index*, acaso não encontrar o valor ele irá retornar `NULL`, outra vantagem é que se não for encontrado você pode definir um valor alternativo, no PHP7 você poderia simplesmente usar:

```php
$config->get('foo.bar.baz') ?? 'valor alternativo';
```

Mas para manter compatibilidade com PHP5 você pode preferencialmente usar o segundo parametro, assim:

```php
$config->get('foo.bar.baz', 'valor alternativo');
```

## Setando valores

Em tempo de execução você pode setar valores assim:

```php
$config->set('foo.bar.baz', 5000);
```

Ao usar assim agora ele irá retornar `500`:

```php
var_dump( $config->get('foo.bar.baz') ); //Irá retornar o valor 500
```

Se fizer assim ele irá retornar um array:

```php
var_dump( $config->get('foo.bar') ); //Irá retornar o valor array( baz => 500 )
```

Assim irá retornar uma "dimensão" acima:

```php
var_dump( $config->get('foo') ); //Irá retornar o valor array( bar => array( baz => 500 ) )
```

Para setar diversos valores você pode usar:

```php
$config->set('foo', 5000);
$config->set('bar', 2000);
$config->set('baz', 2000);
```

Ou:

```php
$config->set('foo', 5000)->set('bar', 2000)->set('baz', 2000);
```

Note que este valores só ficarão disponiveis em tempo de execução e não serão salvos no arquivo

## Resetando os valores

Após usar o setar valores você pode reseta-los usando o método `Config::reload()`

```php
$config = Config::load('foobar')->set('foo', 5000)->set('bar', 2000)->set('baz', 2000);

//... usa os valores aqui ...

//Reseta os valores
$config->reload();
```

## Salvando configurações

Se deseja ajustar um arquivo na pasta `./system/application/Config/` você deve usar o método `Inphinit\Experimental\Config::save()`, por exemplo:

```php
<?php
use Inphinit\App;
use Inphinit\Routing\Route;
use Inphinit\Experimental\Config;

Route::set('GET', '/test', function () {
    $config = Config::load('foobar');

    var_dump( $config->foo ); //Irá retornar: array( bar => baz => 1000 )

    var_dump( $config->get('foo.bar.baz') ); //Irá retornar: 1000

    $config->set('foo.bar.baz', 500);

    var_dump( $config->foo ); //Irá retornar: array( bar => baz => 500 )

    var_dump( $config->get('foo.bar.baz') ); //Irá retornar: 500

    $config->save(); //Salva as modificações feitas no arquivo
});
```

Este método irá retornar `false` acaso falhe em salvar o arquivo.

## Iterando valores de um arquivo de configuração

A classe `Inphinit\Experimental\Config` é estendida da classe `IteratorAggregate` e portanto em um arquivo que tiver algo como:

```php
<?php
return array(
    'foo' => 1000,
    'bar' => 5000,
    'baz' => -1,
    'boo' => 'teste'
);
```

Ao usar assim:

```php
foreach (Config::load('foobar') as $key => $value) {
    echo "Chave: $key - valor: $value<br>";
}
```

E terá um resultado semelhante:

```
Chave: foo - valor: 1000
Chave: bar - valor: 5000
Chave: baz - valor: -1
Chave: boo - valor: teste
```

## Usos para as configurações

As configurações podem ser usadas para vários objetivos, como diferentes *banco de dados*, um **exemplo** de configuração já vem com o inphinit, arquivo `./system/application/Config/mysqlconfig.php`, ele é apenas um exemplo:

```php
<?php
return array(
    'host' => 'localhost',
    'user' => 'root',
    'pass' => '',
    'db'   => 'database'
);
```

Se você tiver mais de um banco de dados em diferentes hosts, ou diferentes configurações necessárias para acessa-lo, você pode criar algo como:

- `./system/application/Config/mysql_host1.php`
- `./system/application/Config/mysql_host2.php`
- `./system/application/Config/mysql_host3.php`

Ou pode isolar em um pasta:

- `./system/application/Config/database/mysql1.php`
- `./system/application/Config/database/mysql2.php`
- `./system/application/Config/database/mysql3.php`

Para ler os arquivos isolados você pode usar assim:

```php
$config = Config::load('database.mysql3'); //irá ler o arquivo ./system/application/Config/database/mysql3.php
```
