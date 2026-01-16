> **Note:** This documentation covers Inphinit 1.0. For the 2.1 documentation, visit: https://inphinit.github.io/en/docs/dom/

---

> This class is <kbd>Experimental</kbd>

It's possible to convert Xml to array or Json, just add the [`Inphinit\Experimental\Dom\Document`](http://inphinit.github.io/api/Inphinit/Experimental/Dom/Document.html) class.

## Convert Xml to array:

For convert DOM to Array use [`Inphinit\Experimental\Dom\Document::toArray`](http://inphinit.github.io/api/Inphinit/Experimental/Dom/Document.html#method_toArray) method:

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

Returns:

```
Array
(
    [root] => Array
        (
            [node] => contents
        )

)
```

## Convert Xml to Json

For convert DOM to Json format use [`Inphinit\Experimental\Dom\Document::toJson`](http://inphinit.github.io/api/Inphinit/Experimental/Dom/Document.html#method_toJson) method:

```php
$doc = new Document;
$doc->loadXML('<root><node>contents</node></root>');

print_r($doc->toJson());
```

## Constants

The [`toArray`](http://inphinit.github.io/api/Inphinit/Experimental/Dom/Document.html#method_toArray) and [`toJson`](http://inphinit.github.io/api/Inphinit/Experimental/Dom/Document.html#method_toJson) functions have 3 constants:

- `Document::SIMPLE`, this is default in `toArray` function, convert normal tags and namespaced tags to Array or Json
- `Document::MINIMAL`, this is default in `toJson` function, convert only normal tags to Array or Json and skip other tags
- `Document::COMPLETE`, convert all tags and attributes to array or json

Using `Document::SIMPLE`:

```php
$doc = new Document;
$doc->loadXML('<root xmlns:book="https://book.io"><node foo="bar" baz="foobar">contents</node><book:tag>baz</book:tag></root>');
print_r($doc->toArray(Document::SIMPLE)); // Document::SIMPLE is optional
```

returns:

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

Using `Document::MINIMAL`:

```php
print_r($doc->toArray(Document::MINIMAL));
```

returns:

```php
Array
(
    [root] => Array
        (
            [node] => contents
        )

)
```

Using `Document::COMPLETE`:

```php
print_r($doc->toArray(Document::COMPLETE));
```

returns:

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

## Saving DOM to file

The [`Inphinit\Experimental\Dom\Document::save`](http://inphinit.github.io/api/Inphinit/Experimental/Dom/Document.html#method_save) function have 3 constants:

- `Document::XML` this is default value in `save` function, convert object to XML and save in a file
- `Document::HTML` convert object to HTML and save in a file
- `Document::JSON` convert object to JSON and save in a file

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

$doc->save('folder/foo.xml', Document::XML); //Save to XML, the Document::XML param é optional
```

Saving to JSON file:

```php
$doc->save('folder/baz.json', Document::JSON);
```

Saving to HTML file:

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

## Array to DOM (XML or HTML)

Creating a Xml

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

Returns:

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

## Using @contents

The `@contents` is optional, so do this:

```php
$xml->fromArray([
    'main' => 'foo bar baz'
]);
```

is equivalent to this:

```php
$xml->fromArray([
    'main' => [
        '@contents' => 'foo bar baz'
    ]
]);
```

The use of `@contents` is only necessary when you need to add attributes with `@attributes`.

## Using @attributes

The `@attributes` allows put attributes to a tag, example:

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

Returns:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<main>
    <container myattr1="value 1" myattr2="value 2">foo bar baz</container>
    <info>foo bar baz info</info>
</main>
```
