> **Nota:** Algumas páginas ainda não puderam ser traduzidas completamente, mas você pode colaborar clicando no botão <kbd>Edit</kbd> que fica na parte superior

## Server requirements

- PHP 5.3.0+
- Multibyte String (GD provavelmente também) (opcional, somente necessário se usar `Inphinit\Helper::toAscii`)
- libiconv (opcional, somente necessário se usar `Inphinit\Helper::toAscii`)
- fileinfo (opcional, somente necessário se usar `Inphinit\File::mime`)
- Apache ou Nginx ou IIS para ambiente de produção

## Instalando

Instale primeiro o [composer](https://getcomposer.org/download/) se não tiver, após isso navegue até a pasta onde ficam os seus projetos via terminal/cmd:

- Se estiver usando um servidor Like-unix provavelmente deverá acessar assim `cd /var/www`
- Se for o Xampp deve ser algo como `cd c:/xampp/htdocs`
- Se for Wamp deve ser algo como `cd c:/wamp/www`
- Se for usar o servidor built-in escolha o lugar que desejar

Então no terminal/cmd execute o seguinte comando (troque `[nome do projeto]` pelo nome que deseja que a pasta tenha, um exemplo seria `blog`):

```
composer create-project inphinit/inphinit:dev-master [nome do projeto]
```

> Se o composer não estiver instalado globalmente use assim:
>
> ```
> php composer.phar create-project inphinit/inphinit:dev-master [nome do projeto]
> ```

Então pelo navegue até a pasta `[nome do projeto]` pelo explorer (windows) ou finder (Mac OSX) ou terminal, assim:

```
cd [nome do projeto]
```

Se não for usar Apache, Nginx ou IIS você pode usar o servidor built-in com o `server.bat` ou `server.sh`. Se for Windows edite o `server.bat` e troque os valores das variaveis `PHP_BIN` e `PHP_INI` pelo caminho da instalação do seu PHP:

```
set PHP_BIN="C:\php\php.exe"
set PHP_INI="C:\php\php.ini"
set HOST_PORT=9000
```

Para iniciar o servidor basta dar um duplo clique `server.bat` ou digitar no cmd/PowerShell isto (aperte Enter após):

```
C:\Users\User> server.bat
```

Se o seu sistema for like-unix (Linux, BSB, Mac OSX) edite as variaveis `PHP_BIN` e `PHP_INI` (dependendo do sistema talvez tenha que trocar o caminho do bash em `#!/bin/bash`):

```
#!/bin/bash
PHP_BIN="/usr/bin/php"
PHP_INI="/etc/php5/cli/php.ini"
HOST_PORT=9000
```

No terminal digite isto:

```
$ ./server.sh
```

## Configurações

No `index.php` existem 4 constantes:

```php
define('INPHINIT_START', microtime(true));
define('INPHINIT_ROOT', rtrim(strtr(dirname(__FILE__), '\\', '/'), '/') . '/');
define('INPHINIT_PATH', INPHINIT_ROOT . 'system/');
define('INPHINIT_COMPOSER', false);
```

A única que você precisará ajustar `INPHINIT_COMPOSER`, se definir `true` você irá usar o composer-autoload, se `false` você irá o `inphinit-autoload` (este é mais recomendo por ser mais rápido e eficiente)

No `./system/application/Config/config.php` existem 3 variáveis:

```php
'appdata_expires' => 86400, //Usado para definir o tempo de vida limite dos arquivos na pasta ./system/storage/temp
'developer'       => true,  //Define se o ambiente é de produção ou desenvolvimento
'maintenance'     => false  //Se `true` irá desativar as Routas e o evento 'ready'
```

No arquivo `./system/dev.php` você pode adicionar eventos, funções e criar rotas que serão disponiveis apenas no ambiente de desenvolvimento, um exemplo para uma View exibir erros que ocorrem:

```php
<?php

use Inphinit\Experimental\Debug;

Debug::view('error', 'debug.error');
```

> Não é necessário configurar `error_reporting` ou `display_errors` manualmente, o framework configura isto sozinho conforme o tipo de ambiente que você estiver

## Apache

After create your project in Apache folder (eg. `/var/www`, `c:/wamp/www`, `c:/xampp/htdcos`, etc) access in your browser this address `http://localhost/[project_name]/generate-htaccess.php` (replace `[project_name]` by folder project name), if using production navigate to `http://example/generate-htaccess.php` or other machine in your network navigate to IP server, example `http://10.0.0.20/generate-htaccess.php`. No needs copy output from web-browser `.htaccess` has already been generated.

## Nginx

You can navigate to `http://localhost/[project_name]/generate-ngix.php` or use cmd or PowerShell (`CLI`), in project folder perform this command:

```
php generate-nginx.php
```

After copy the output contents and edit `nginx.conf` in Nginx folder, for more details see https://www.nginx.com/resources/wiki/start/topics/examples/full/

## Testing server

To simplify checking the server requirements cited in [Server requirements](#server-requirements), you can navigate to `http://localhost/[project_name]/check.php`
