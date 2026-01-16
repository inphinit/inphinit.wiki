> **Note:** This documentation covers Inphinit 1.0. For the 2.1 documentation, visit: https://inphinit.github.io/en/docs/http/content-negotiation.html

---

> See details about content negotiation in [[HTTP Content Negotiation]]

Provides different formats:

```php
<?php
use Inphinit\App;
use Inphinit\Routing\Route;
use Inphinit\Experimental\Dom\Document;
use Inphinit\Experimental\Http\Negotiation;

Route::set('GET', '/foobar', function () {
    $negotiation = new Negotiation;
    $type = $negotiation->getAccept();

    $data = array(
        'catalog' => array(
            'book' => array(
                array(
                    'author' => 'Stephen King',
                    'title' => 'Under the Dome'
                ), array(
                    'author' => 'H. P. Lovecraft',
                    'title' => 'The Call of Cthulhu'
                )
            )
        )
    );

    if ($type === 'application/xml' || $type === 'text/xml') {
        Response::type($type . ';charset=UTF-8');

        $doc = new Document;
        $doc->fromArray($data);

        return $data;
    } else if ($type === 'application/json') {
        Response::type($type . ';charset=UTF-8');

        return json_encode($data);
    } else {
        App::stop(406, 'Not Acceptable');
    }
});
```

If prefer XML format:

```
GET /foobar HTTP/1.1
Host: localhost:9000
Accept: application/xml,text/xml,application/json;q=0.9
Connection: Keep-Alive
```

If prefer JSON format:

```
GET /foobar HTTP/1.1
Host: localhost:9000
Accept: application/json,application/xml;q=0.9
Connection: Keep-Alive
```
