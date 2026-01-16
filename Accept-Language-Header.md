> **Note:** This documentation covers Inphinit 1.0. For the 2.1 documentation, visit: https://inphinit.github.io/en/docs/http/content-negotiation.html

---

> See details about content negotiation in [[HTTP Content Negotiation]]

Load language configuration specific:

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
            $langConfig = Config::load(sprintf('i8n.%s', $lang['value'])); //read configs from `./system/application/Config/i8n/` folder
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

Custom view:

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

Customizando a view usando `Inphinit\Experimental\Config`:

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
