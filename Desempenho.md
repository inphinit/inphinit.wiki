O Inphinit tem um baixo consumo e uma ótima performance, embora todos estejam escritos apenas em PHP (há frameworks escritos em `C` ou `C++`). Isto é devido à simplicidade de como foi escrito, mas ao mesmo tempo fornecendo as características básicas para desenvolver um bom projeto.

Você pode realizar os seus próprios testes usando ferramentas como [ApacheBench](https://httpd.apache.org/docs/2.4/programs/ab.html) and using a [`memory_get_peak_usage`](http://php.net/manual/en/function.memory-get-peak-usage.php)

Alguns testes:

## Pico de memória

Adicione algo como isto em seu `index.php`:

```php
<?php
register_shutdown_function(function () {
    echo round(memory_get_peak_usage() / 1024, 2), 'Kb';
});

define('INPHINIT_START', microtime(true));
...
```

Resultados

- Em modo de desenvolvimento + [`Inphinit\Experimental\Debug`](http://inphinit.github.io/api/Inphinit/Experimental/Debug.html) + Controller com View:
  - 441.41Kb
- Em modo de produção + Controller com View:
  - 385.2Kb
- Em modo de desenvolvimento + [`Inphinit\Experimental\Debug`](http://inphinit.github.io/api/Inphinit/Experimental/Debug.html) + Controller com `return` (sem View):
  - 441.34Kb
- In Em modo de produção + Controller com `return` (sem View):
  - 364.84Kb

## Requisições por segundo

Ferramentas usadas nos testes:

- ApacheBench 2.3

Máquina testada:

- Intel(R) Core(TM) i5  M 460@ 2.53Ghz
- 7.8 GB RAM
- Windows 7 (64bit)
- Apache/2.4.3 (Win64)
- PHP 5.6.14 (x64)

Comando:

```
ab -n 1000 -c 10 http://localhost/inphinit/
```

Resultados:

- No modo de desenvolvimento + [`Inphinit\Experimental\Debug`](http://inphinit.github.io/api/Inphinit/Experimental/Debug.html) + Controller com View:
  - 582.75 rps
- Em modo de produção + Controller com View:
  - 577.50 rps
- No modo de desenvolvimento + [`Inphinit\Experimental\Debug`](http://inphinit.github.io/api/Inphinit/Experimental/Debug.html) + Controller com `return` (sem View):
  - 582.75 rps
- Em modo de produção + Controller com `return` (sem View):
  - 772.32 rps

##### Alternativas para o ApacheBench

- http://jperfmeter.sourceforge.net
- https://www.joedog.org/siege-home/
- http://www.acme.com/software/http_load/
- http://jmeter.apache.org
