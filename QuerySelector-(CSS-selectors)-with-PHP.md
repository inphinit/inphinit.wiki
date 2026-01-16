> **Note:** This documentation covers Inphinit 1.0. For the 2.1 documentation, visit: https://inphinit.github.io/en/docs/dom/css-selector.html

Using Inphinit framework is possible manipulate DOM 

Using Inphinit framework it is possible to manipulate DOM more easily, besides being able to convert DOM to other formats
 ([[DOM, XML, HTML, JSON and Arrays]]), you can also use similar selectors to the CSS, jQuery, `document.querySelectorAll` directly with [`Inphinit\Experimental\Dom\Document`](http://inphinit.github.io/api/Inphinit/Experimental/Dom/Document.html) and [`Inphinit\Experimental\Dom\Selector`](http://inphinit.github.io/api/Inphinit/Experimental/Dom/Selector.html)

It is similar to the [`DOMXPath`](http://php.net/manual/en/class.domxpath.php) (and is extended from this class), internally it works its selectors as XPath, something like `div > p` will be treated as `//div/p`

### Using CSS selectors with DOMDocument

```php
<?php
use Inphinit\Routing\Route;
use Inphinit\Experimental\Dom\Document;

Route::set('GET', '/test', function () {

    $dom = new Document;
    $dom->loadHTML('<html>
    <head>
    </head>
    <body>
        <div x=\'abc"def\'>Hello World!</div>
    </body>
    </html>');

    $elements = $dom->query('body > div');

    var_dump($elements);

});
```

Returns [`DOMNodeList`](http://php.net/manual/en/class.domnodelist.php) 2 elements, like this:

```
object(DOMNodeList)#7 (1) {
  ["length"]=>
  int(1)
}
```

### Reading an external page

Just use [`Document::loadHTMLFile`](https://inphinit.github.io/api/Inphinit/Experimental/Dom/Document.html#method_loadHTMLFile)

> If `allow_url_fopen` is disabled in` php.ini` then you can use curl with `Document::loadHTML`

```php
<?php
use Inphinit\Routing\Route;
use Inphinit\Experimental\Dom\Document;

Route::set('GET', '/test', function () {

    $dom = new Document;
    $dom->loadHTMLFile('https://inphinit.github.io/');

    $elements = $dom->query('body > div');

    var_dump($elements);

});

```

Returns `DOMNodeList` 3 elements, like this:

```
object(DOMNodeList)#7 (1) {
  ["length"]=>
  int(2)
}
```

### CSS selectors supported

Inphinit supports a limited number of selectors, but we're improving it as possible, the selectors supported for now are:

Selector | Description | Note
--- | --- | ---
`*` | any element (universal selector) | -
`E` | an element of type `E` | -
`E.warning` | an `E` element whose class is `warning` (class selector) | -
`E#myid` | an `E` element with ID equal to `myid` (ID selector) | -
`E F` | an `F` element descendant of an `E` element (descendant combinator) | -
`E > F` | an `F` element child of an `E` element (child combinator) | -
`E + F` | an `F` element immediately preceded by an `E` element | -
`E ~ F` | an `F` element preceded by an `E` element | -
`E[foo]` | an `E` element with a `foo` attribute | -
`E[foo="bar"]` | an `E` element whose `foo` attribute value is exactly equal to `bar` | -
`E[foo="bar" i]` | To match attribute values case-insensitively, the attribute selector may include the identifier `i` before the closing bracket `]` | also supported by `^=`, `$=`, `*=` and `\|=`
`E[foo~="bar"]` | an `E` element whose `foo` attribute value is a list of whitespace-separated values, one of which is exactly equal to `bar` | -
`E[foo^="bar"]` | an `E` element whose `foo` attribute value begins exactly with the string `bar` | -
`E[foo$="bar"]` | an `E` element whose `foo` attribute value ends exactly with the string `bar` | -
`E[foo*="bar"]` | an `E` element whose `foo` attribute value contains the substring `bar` | -
`E[foo\|="en"]` | an `E` element whose `foo` attribute has a hyphen-separated list of values beginning (from the left) with "en" | -
`E:empty` | an `E` element that has no children (including text nodes) | -
`E:lang(fr)` | an element of type `E` in language `fr` | -
`E:first-child` | an `E` element, first child of its parent | -
`E:last-child` | an `E` element, last child of its parent | -
`E:nth-child(n)` | an `E` element, the n-th child of its parent | only a few combinations are supported, like: `:nth-child(<a>n+<b>)`, `:nth-child(<a>n)`, `:nth-child(<a>)`, `:nth-child(even)`, `:nth-child(odd)` (`<a>` and `<b>` represents numbers in form)
`E:contains(bar)` | an `E` element whose contents contains the substring `bar` | non-standard
`E:contains-child(bar)` | an `E` element whose contents contains the substring `bar` only on nodeTexts that are direct children | non-standard
