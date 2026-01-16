> **Nota:** Esta documentação abrange o Inphinit 1.0. Para a documentação da versão 2.1, visite: https://inphinit.github.io/en/docs/http/content-negotiation.html

---

> Veja mais detalhes sobre negociação de conteudo em [[Negociação de Conteúdo HTTP]]

Carregando configurações de um idioma especifico:

```php
<?php
use Inphinit\App;
use Inphinit\Routing\Route;
use Inphinit\Experimental\Config;
use Inphinit\Experimental\Http\Negotiation;

Route::set('GET', '/foobar', function () {
    $negotiation = new Negotiation;
    $langs = $negotiation->acceptLanguage();

    $langConfig = null;
    $currentLang = null;

    foreach ($langs as $lang) {
        try {
            $langConfig = Config::load(sprintf('i8n.%s', $lang['value'])); //lê configurações da pasta `./system/application/Config/i8n/`
            $currentLang = $lang['value'];
            break;
        } catch (Exception $ee) {}
    }

    if (!$currentLang) {
        App::stop(406, 'Not Acceptable');
    }

    ...
});
```

Customizando view:

```php
<?php
use Inphinit\App;
use Inphinit\Viewing\View;
use Inphinit\Routing\Route;
use Inphinit\Experimental\Http\Negotiation;

Route::set('GET', '/foobar', function () {
    $negotiation = new Negotiation;
    $langs = $negotiation->acceptLanguage();

    $availableLangs = array( 'pt-br', 'en' );
    $currentLang = null;

    foreach ($langs as $lang) {
        if (in_array($lang['value'], $availableLangs)) {
            $currentLang = $lang['value'];
            break;
        }
    }

    switch ($currentLang)
    {
        case 'pt-BR':
        case 'pt-PT':
        case 'pt':
            $values = array(
                'title' => 'Olá mundo!',
                'description' => 'Seja bem vindo'
            );
        break;

        case 'de':
            $values = array(
                'title' => 'Hallo Welt!',
                'description' => 'Herzlich willkommen'
            );
        break;

        default:
            App::stop(406, 'Not Acceptable');
    }

    View::render('example', $values);
});
```

Custom view from `Inphinit\Experimental\Config`:

```php
<?php
use Inphinit\App;
use Inphinit\Viewing\View;
use Inphinit\Routing\Route;
use Inphinit\Experimental\Config;
use Inphinit\Experimental\Http\Negotiation;

Route::set('GET', '/foobar', function () {
    $negotiation = new Negotiation;
    $langs = $negotiation->acceptLanguage();

    $currentLang = null;

    foreach ($langs as $lang) {
        try {
            $langConfig = Config::load(sprintf('i8n.%s', $lang['value'])); //lê configurações da pasta `./system/application/Config/i8n/`
            $currentLang = $lang['value'];
            break;
        } catch (Exception $ee) {}
    }

    if (!$currentLang) {
        App::stop(406, 'Not Acceptable');
    }

    View::render('example', array(
        'title' => $langConfig->title,
        'description' => $langConfig->description
    ));
});
```
