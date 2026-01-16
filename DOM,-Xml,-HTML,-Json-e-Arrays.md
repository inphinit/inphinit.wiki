> **Nota:** Esta documentação abrange o Inphinit 1.0. Para a documentação da versão 2.1, visite: https://inphinit.github.io/pt/docs/dom/

---

> Esta classe é <kbd>Experimental</kbd>

É possível converter xml para array ou json, basta adicionar [`Inphinit\Experimental\Dom\Document`](http://inphinit.github.io/api/Inphinit/Experimental/Dom/Document.html) no seu script

## Converter Xml para array:

Para converter para Array use o método [`Inphinit\Experimental\Dom\Document::toArray`](http://inphinit.github.io/api/Inphinit/Experimental/Dom/Document.html#method_toArray):

```php
<?php
use Inphinit\Routing\Route;
use Inphinit\Experimental\Dom\Document;

Route::set('ANY', '/', function ()
{
    $doc = new Document;
    $doc->loadXML('<root><node>contents</node></root>');

    print_r($doc->toArray());
});
```

Retorna:

```
Array
(
    [root] => Array
        (
            [node] => contents
        )

)
```

## Converter Xml para Json

Para converter para Json use o método [`Inphinit\Experimental\Dom\Document::toJson`](http://inphinit.github.io/api/Inphinit/Experimental/Dom/Document.html#method_toJson):

```php
$doc = new Document;
$doc->loadXML('<root><node>contents</node></root>');

print_r($doc->toJson());
```

## Constantes

As funções [`toArray`](http://inphinit.github.io/api/Inphinit/Experimental/Dom/Document.html#method_toArray) e [`toJson`](http://inphinit.github.io/api/Inphinit/Experimental/Dom/Document.html#method_toJson) possuem 3 constantes:

- `Document::SIMPLE`, esta é padrão com a função `toArray`, ele adiciona tags normais e tags com namespace para o array ou json
- `Document::MINIMAL`, esta é padrão com a função `toJson`, ele adiciona apenas tags normais o array ou json
- `Document::COMPLETE`, esta constante adicionar tags normais, tags com namespace e atributos para o array ou json

Usando `Document::SIMPLE`:

```php
$doc = new Document;
$doc->loadXML('<root xmlns:book="https://book.io"><node foo="bar" baz="foobar">contents</node><book:tag>baz</book:tag></root>');
print_r($doc->toArray(Document::SIMPLE)); // Document::SIMPLE é opcional
```

retorna:

```php
Array
(
    [root] => Array
        (
            [node] => contents
            [book:tag] => baz
        )

)
```

Usando `Document::MINIMAL`:

```php
$doc = new Document;
$doc->loadXML('<root xmlns:book="https://book.io"><node foo="bar" baz="foobar">contents</node><book:tag>baz</book:tag></root>');

print_r($doc->toArray(Document::MINIMAL));
```

retorna:

```php
Array
(
    [root] => Array
        (
            [node] => contents
        )

)
```

Usando `Document::COMPLETE`:

```php
$doc = new Document;
$doc->loadXML('<root xmlns:book="https://book.io"><node foo="bar" baz="foobar">contents</node><book:tag>baz</book:tag></root>');

print_r($doc->toArray(Document::COMPLETE));
```

retorna:

```php
Array
(
    [root] => Array
        (
            [@attributes] => Array
                (
                    [xmlns:xml] => http://www.w3.org/XML/1998/namespace
                    [xmlns:book] => https://book.io
                )

            [@contents] => Array
                (
                    [node] => Array
                        (
                            [@attributes] => Array
                                (
                                    [foo] => bar
                                    [baz] => foobar
                                )

                            [@contents] => contents
                        )

                    [book:tag] => baz
                )

        )

)
```

## Salvando o DOM para um documento

A função [`Inphinit\Experimental\Dom\Document::save`](http://inphinit.github.io/api/Inphinit/Experimental/Dom\Document.html#method_save) possue 3 constantes:

- `Document::XML` este é o valor padrão na função `save`, converte o objeto para XML e salva em um arquivo
- `Document::HTML` converte o objeto para HTML e salva em um arquivo
- `Document::JSON` converte o objeto para JSON e salva em um arquivo

```php
$doc = new Document;
$doc->fromArray([
    'catalog' => [
        'book' => [
            [
                'author' => 'Stephen King',
                'title' => 'Under the Dome'
            ], [
                'author' => 'H. P. Lovecraft',
                'title' => 'The Call of Cthulhu'
            ]
        ]
    ]
]);

$doc->save('folder/foo.xml', Document::XML); //Salva para XML, o parâmetro Document::XML é opcional
```

Salvando para um documento Json:

```php
$doc->save('folder/baz.json', Document::JSON);
```

Salvando para um documento HTML:

```php
$doc = new Document;
$doc->fromArray([
    'html' => [
        'body' => [
            'p' => [
                'foo bar baz',
                'bar foo baz',
                'baz foo bar',
            ]
        ]
    ]
]);

$doc->save('doc.html', Document::HTML);
```

## Array para DOM (XML ou HTML)

Criando um Xml

```php
$xml->fromArray([
    'main' => [
        'header' => 'my header',
        'container' => [
            'section' => [
                'section 1',
                'section 2',
                'section 3'
            ]
        ],
        'footer' => 'my footer',
    ]
]);
```

Retorno:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<main>
    <header>my header</header>
    <container>
        <section>section 1</section>
        <section>section 2</section>
        <section>section 3</section>
    </container>
    <footer>my footer</footer>
</main>
```

## Usando @contents

O `@contents` é opcional, fazer isto:

```php
$xml->fromArray([
    'main' => 'foo bar baz'
]);
```

é equivalente a isto:

```php
$xml->fromArray([
    'main' => [
        '@contents' => 'foo bar baz'
    ]
]);
```

O uso do `@contents` só **se faz necessário** quando precisar adicionar atributos com `@attributes`

## Usando @attributes

A opção `@attributes` permite adicionar atributos para uma tag

```php
$xml->fromArray([
    'main' => [
        'container' => [
            '@attributes' => [
                'myattr1' => 'value 1',
                'myattr2' => 'value 2'
            ],
            '@contents' => 'foo bar baz'
        ],
        'info' => 'foo bar baz info'
    ]
]);
```

Retorna:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<main>
    <container myattr1="value 1" myattr2="value 2">foo bar baz</container>
    <info>foo bar baz info</info>
</main>
```
