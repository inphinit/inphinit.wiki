> **Nota:** Esta documentação abrange o Inphinit 1.0. Para a documentação da versão 2.1, visite: https://inphinit.github.io/pt/docs/experimental/storage.html

## [Classe Inphinit\File](http://inphinit.github.io/api/Inphinit/File.html)

Está classe contém algumas funções para "ajudar" a verificar os arquivos

### Nomes de arquivos em Case-sensitive

Verificar usando case-sensitive se o arquivo existe (isto ajuda a portar o seu projeto de Windows para sistemas Unix-like), exemplo no Windows:

```php
File::exists(INPHINIT_PATH . 'main.php'); //Retorna true
File::exists(INPHINIT_PATH . 'MAIN.php'); //Retorna false
File::exists(INPHINIT_PATH . 'Main.php'); //Retorna false
File::exists(INPHINIT_PATH . 'main.PHP'); //Retorna false
File::exists(INPHINIT_PATH . 'MAIN.PHP'); //Retorna false
```

Usando `file_exists` no Windows:

```php
file_exists(INPHINIT_PATH . 'main.php'); //Retorna true
file_exists(INPHINIT_PATH . 'MAIN.php'); //Retorna true
file_exists(INPHINIT_PATH . 'Main.php'); //Retorna true
file_exists(INPHINIT_PATH . 'main.PHP'); //Retorna true
file_exists(INPHINIT_PATH . 'MAIN.PHP'); //Retorna true
```

Se mover o seu projeto to um servidor linux por exemplo, você talvez tenha problemas se usar `file_exists`, isto porque é muito fácil confundir os nomes dos arquivos em ambientes que usam case-insensitive

### Obtendo as permissões de um arquivo ou pasta

Retorna as permissões de um arquivo ou pasta em formato octal ou completo (não funciona em Windows), exemplo:

```php
File::permission(INPHINIT_PATH . 'main.php'); //Retorna uma string no formato octal, exemplo: 0777
File::permission(INPHINIT_PATH . 'main.php', true); //Retorna formato simbolico, exemplo: urwxrwxrwx
```

### Obtendo o mime-type de um arquivo

É equivalente ao `finfo_open(FILEINFO_MIME_TYPE)` ou `mime_content_type`, exemplo:

```php
File::mime(INPHINIT_PATH . 'main.php');
```

### Mostrando o arquivo no output/saída

Mostra o conteúdo do arquivo na saída e usa o `flush()` em arquivos grandes

```php
File::output('bigfile.iso');
```

"Limitando o download" em microssegundos (um microssegundo é um milionésimo de um segundo)

```php
File::output('bigfile.iso', 102400, 5000);
```

Usando `Inphinit\Http\Response::download`, exemplo:

```php
<?php
namespace Controller;

use Inphinit\App;
use Inphinit\Http\Response;

class Examples
{
    public function foo()
    {
        Response::download('foo-example.iso'); //Irá forçar o navegador a fazer download, o argumento é nome, pode mudar

        App::on('ready', function () {
            File::output('c:/Users/Inphinit/bigfile.iso');
        });
    }
}
```

## [Classe Inphinit\Storage](http://inphinit.github.io/api/Inphinit/Storage.html)

Está classe é usada para manipular os arquivos e pastas dentro da pasta `./system/storage`

Obtendo o caminho completo aonde está localizado pasta `storage`:

```php
Storage::path(); //Retorna like this: /var/www/project1/system/storage/
```

Determina a possível localização de um arquivo dentro da pasta `storage`:

```php
//Retorna algo como /var/www/project1/system/storage/ola.txt
Storage::resolve('ola.txt');

//Retorna algo como /var/www/project1/system/storage/foo/bar/1/2/ola.txt
Storage::resolve('foo/bar/baz/../1/2/3/../ola.txt');
```

Cria arquivos na pasta storage:

```php
Storage::put('foo.txt'); //Cria um arquivo vazio
Storage::put('baz.txt', 'Hello, world'); //Cria um arquivo e adiciona o conteudo "Hello, world"
```

Remove arquivos dentro da pasta `storage`, se o arquivo existir e for removido irá retornar `true`, caso contrário retorna `false`:

```php
Storage::remove('foo.txt');
Storage::remove('log/baz.txt');
```

Cria arquivos na pasta log:

```php
Storage::log('foo.txt'); //Cria um arquivo vazio
Storage::log('baz.txt', 'Hello, world'); //Cria um arquivo e adiciona o conteúdo "Hello, world"
```

Cria um arquivo temporário:

```php
//Cria um arquivo vazio temporário e retorna algo como: /var/www/project1/system/storage/tmp/~59o6hm8cp541.tmp
Storage::temp();

//Cria um arquivo temporário, escreve nele "Hello, world" e retorna o caminho completo
Storage::temp('Hello, world');
```

Compara os arquivos pela última data de modificação e compara com `appdata_expires` do arquivo `./application/Config/config.php`, se tiver passado o tempo limite de vida o irá tentar remover o arquivo:

```php
Storage::autoclean();
```

Limpando outras pastas

```php
Storage::autoclean('session'); //Limpa ./system/storage/session/ folder
Storage::autoclean('foo/bar'); //Limpa ./system/storage/foo/bar/ folder
```

Customizando o tempo de vida

```php
//Exclui arquivos dentro da pasta ./system/storage/foo/bar/ que não recebem modificações a mais de uma hora
Storage::autoclean('foo/bar', 3600);
```

### Criando e excluindo pastas inteiras

Criando pastas dentro de `./storage`:

```php
Storage::createFolder('foo'); //Cria a pasta foo
Storage::createFolder('foo/bar/baz'); //Criando pastas recursivamente
```
> Todas as pastas dentro de `storage` são criadas usando a permissão 0600 (se for Unix-like), você só pode alterar usando `chmod`

Excluindo um pasta inteira recursivamente, neste exemplo a pasta `./bar/` e seu conteúdo serão removidos, mas a pasta `./foo/` permanece:

```php
Storage::removeFolder('foo/baz'); //Deleta todo o conteúdo de ./baz e depois remover a pasta ./baz
```
