Usando Inphinit framework é possivel manipular DOM mais fácilmente, além de poder converter DOM para outros formatos ([[DOM, XML, HTML, JSON and Arrays]]), você também pode usar seletores semelhantes aos do CSS, jQuery, `document.querySelectorAll` diretamente com [`Inphinit\Experimental\Dom\Document`](http://inphinit.github.io/api/Inphinit/Experimental/Dom/Document.html) `E` [`Inphinit\Experimental\Dom\Query`](http://inphinit.github.io/api/Inphinit/Experimental/Dom/Query.html)

Ele é semelhante ao [`DOMXPath`](http://php.net/manual/en/class.domxpath.php) (e é estendido desta classe), internamente ele trabalha os seus seletores como XPath, algo como `div > p` será tratado como `//div/p`

### Usando seletores CSS com DOMDocument

```php
<?php
use Inphinit\Routing\Route;
use Inphinit\Experimental\Dom\Document;

Route::set('GET', '/teste', function () {

    $dom = new Document;
    $dom->loadHTML('<html>
    <head>
    </head>
    <body>
        <div x=\'abc"def\'>Olá mundo!</div>
    </body>
    </html>');

    $elementos = $dom->query('body > div');

    var_dump($elementos);

});
```

Será retornado um [`DOMNodeList`](http://php.net/manual/en/class.domnodelist.php) com 2 elementos, assim:

```
object(DOMNodeList)#7 (1) {
  ["length"]=>
  int(2)
}
```

### Lendo uma página externa

Basta usar [`Document::loadHTMLFile`](https://inphinit.github.io/api/Inphinit/Experimental/Dom/Document.html#method_loadHTMLFile)

> Se o `allow_url_fopen` estiver desabilitado no `php.ini` então você pode usar curl com `Document::loadHTML`

```php
<?php
use Inphinit\Routing\Route;
use Inphinit\Experimental\Dom\Document;

Route::set('GET', '/test', function () {

    $dom = new Document;
    $dom->loadHTMLFile('https://inphinit.github.io/pt/');

    $elementos = $dom->query('body > div');

    var_dump($elementos);

});

```

Será retornado um `DOMNodeList` com 3 elementos, assim:

```
object(DOMNodeList)#7 (1) {
  ["length"]=>
  int(2)
}
```

### Seletores CSS suportados

O Inphinit suporta um numero limitado de seletores, mas estamos melhorando isto conforme possivel, os seletores suportados por enquanto são:

Seletor | Descrição | Nota
--- | --- | ---
`*` | Qualquer (selector universal) | -
`E` | Qualquer elemento do tipo `E` | -
`E.warning` | Retorna elementos `E` cujo o class é `warning` (class selector) | -
`E#myid` | Um elemento `E` com ID igual a `myid` (ID selector) | -
`E F` | Retorna elementos `F` decendente de de elementos `E` (descendant combinator) | -
`E > F` | Retorna elementos `F` filho de de elementos `E` (child combinator) | -
`E + F` | Retorna elementos `F` imediatamente precedido por um elemento `E` | -
`E ~ F` | Retorna elementos `F` precedido por um `E` | -
`E[foo]` | Retorna elementos `E` com atributo `foo` | -
`E[foo="bar"]` | Retorna elementos `E` cujo valor do atributo `foo` é exatamente igual `bar` | -
`E[foo~="bar"]` | Retorna elementos `E` cujo valor do atributo `foo` is a list of whitespace-separated values, one of which is exactly equal to `bar` | -
`E[foo^="bar"]` | Retorna elementos `E` cujo valor do atributo `foo` começe exatamente com a string string `bar` | -
`E[foo$="bar"]` | Retorna elementos `E` cujo valor do atributo `foo` termine exatamente com a string `bar` | -
`E[foo*="bar"]` | Retorna elementos `E` cujo valor do atributo `foo` contenha a substring `bar` | -
`E[foo\|="en"]` | Retorna elementos `E` cujo valor do atributo `foo` possua um lista de valores separadas por hifens que comece com `en-` (a partir da esquerda) | -
`E:empty` | Retorna elementos `E` que não possua filhos (incluindo text nodes) | -
`E:lang(fr)` | Retorna elementos `E` cujo o idioma seja `fr` (equivale ao `E[foo|="fr"]`) | -
`E:first-child` | Retorna elementos `E` que seja o primeiro filho do elemento pai | -
`E:last-child` | Retorna elementos `E` que seja o ultimo filho do elemento pai | -
`E:nth-child(n)` | Retorna elementos `E` o n-ésimo filho do elemento pai | suporta apenas algumas combinações, como: `:nth-child(<a>n+<b>)`, `:nth-child(<a>n)`, `:nth-child(<a>)`, `:nth-child(even)`, `:nth-child(odd)` (`<a>` e `<b>` representam os numeros na formula)
`E:contains(foo)` | Retorna elementos `E` cujo conteundo tenha a substring `bar` | não padronizado
