> Veja mais detalhes sobre negociação de conteudo em [[Negociação de Conteúdo HTTP]]

Carregando configurações de um idioma especifico:

```php
<?php
use Inphinit\App;
use Inphinit\Routing\Route;
use Inphinit\Experimental\Http\Negotiation;

Route::set('GET', '/foobar', function () {
    $negotiation = new Negotiation;
    $langs = $negotiation->languages();

    $availableLangs = array( 'pt-br', 'en' );
    $currentLang = null;

    foreach ($langs as $lang) {
        if (in_array($lang['value'], $availableLangs)) {
            App::config(sprintf('i8n.%s', $lang['value']));
            $currentLang = $lang['value'];
            break;
        }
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
    $langs = $negotiation->languages();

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
