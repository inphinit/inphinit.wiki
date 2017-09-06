> This class is <kbd>Experimental</kbd>

It's possible to convert Xml to array or Json, just add the [`Inphinit\Experimental\Dom`](http://inphinit.github.io/api/Inphinit/Experimental/Dom.html) class.

## Convert Xml to array:

For convert DOM to Array use [`Inphinit\Experimental\Dom::toArray`](http://inphinit.github.io/api/Inphinit/Experimental/Dom.html#method_toArray) method:

```php
<?php
use Inphinit\Routing\Route;
use Inphinit\Experimental\Dom;

Route::set('ANY', '/', function ()
{
    $doc = new Dom;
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

For convert DOM to Json format use [`Inphinit\Experimental\Dom::toJson`](http://inphinit.github.io/api/Inphinit/Experimental/Dom.html#method_toJson) method:

```php
$doc = new Dom;
$doc->loadXML('<root><node>contents</node></root>');

print_r($doc->toJson());
```

## Constants

The [`toArray`](http://inphinit.github.io/api/Inphinit/Experimental/Dom.html#method_toArray) and [`toJson`](http://inphinit.github.io/api/Inphinit/Experimental/Dom.html#method_toJson) functions have 3 constants:

- `Dom::SIMPLE`, this is default in `toArray` function, convert normal tags and namespaced tags to Array or Json
- `Dom::MINIMAL`, this is default in `toJson` function, convert only normal tags to Array or Json and skip other tags
- `Dom::COMPLETE`, convert all tags and attributes to array or json

Using `Dom::SIMPLE`:

```php
$doc = new Dom;
$doc->loadXML('<root xmlns:book="https://book.io"><node foo="bar" baz="foobar">contents</node><book:tag>baz</book:tag></root>');
print_r($doc->toArray(Dom::SIMPLE)); // Dom::SIMPLE is optional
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

Using `Dom::MINIMAL`:

```php
...
print_r($doc->toArray(Dom::MINIMAL));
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

Using `Dom::COMPLETE`:

```php
...
print_r($doc->toArray(Dom::COMPLETE));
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

The [`Inphinit\Experimental\Dom::save`](http://inphinit.github.io/api/Inphinit/Experimental/Dom.html#method_save) function have 3 constants:

- `Dom::XML` this is default value in `save` function, convert object to XML and save in a file
- `Dom::HTML` convert object to HTML and save in a file
- `Dom::JSON` convert object to JSON and save in a file

```php
$doc = new Dom;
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

$doc->save('folder/foo.xml', Dom::XML); //Save to XML, the Dom::XML param é optional
```

Saving to JSON file:

```php
$doc->save('folder/baz.json', Dom::JSON);
```

Saving to HTML file:

```php
$doc = new Dom;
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

$doc->save('doc.html', Dom::HTML);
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

```
<?xml version="1.0" encoding="UTF-8"?>
<main>
    <container myattr1="value 1" myattr2="value 2">foo bar baz</container>
    <info>foo bar baz info</info>
</main>
```
