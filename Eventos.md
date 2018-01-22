> **Nota:** Algumas páginas ainda não puderam ser traduzidas, mas você pode colaborar clicando no botão <kbd>Edit</kbd> que fica na parte superior

Para usar primeiro adicione [`Inphinit\App`](http://inphinit.github.io/api/Inphinit/App.html) in main.php or Controller, Model, etc, por exemplo:

```php
<?php
use Inphinit\App;
```

Você pode criar um evento assim:

```php
App::on('foobar', function () {
    //Something...
});
```

E para disparar chame assim:

```php
App::trigger('foobar');
```

## Eventos nativos

Nome           | Disparado
---            | ---
`init`         | Quando o [`App::exec`](http://inphinit.github.io/api/Inphinit/App.html#method_exec) é chamado (veja [start.php](https://github.com/inphinit/inphinit/blob/master/system/boot/start.php)), este evento não é executado ocorre uma Exception no `main.php` ou` dev.php`
`changestatus` | É executado após o `init` e sempre que chama os métodos [`App::stop`](http://inphinit.github.io/api/Inphinit/App.html#method_stop) ou [`Response::status`](http://inphinit.github.io/api/Inphinit/Http/Response.html#method_status) (veja os detalhes em [[Repostas HTTP|Resposta HTTP#changing-http-status-code]])
`maintenance`  | Quando estiver em modo de manutenção
`ready`        | Quando o Controller é executado sem erros
`finish`       | Quando [`App::exec`](http://inphinit.github.io/api/Inphinit/App.html#method_exec) termina
`error`        | Quando ocorre erros ou Exceptions
`terminate`    | Quando a execução do script termina ou quando `exit()`, `die('')`, [`App::stop`](http://inphinit.github.io/api/Inphinit/App.html#method_stop) são chamados

## Exemplos de uso dos Eventos

- Capturando erros e salvando em um log:

  ```php
  use Inphinit\Storage;

  App::on('error', function ($type, $message, $file, $line) {
      Storage::log('error.log', $message . ' - ' . $file . ':' . $line);
  });
  ```

- Testando uso de memória quando o script finaliza:

  ```php
  App::on('terminate', function ($type, $message, $file, $line) {
      echo round(memory_get_peak_usage() / 1024, 2), 'Kb';
  });
  ```

- Cria uma página customizada no modo de manutenção:

  ```php
  use Inphinit\Viewing\View;

  App::on('changestatus', function ($status, $msg) {
      if ($status === 503) {
          View::render('maintenancepage');
      }
  });
  ```
