> **Nota:** Esta documentação abrange o Inphinit 1.0. Para a documentação da versão 2.1, visite: https://inphinit.github.io/pt/docs/http/content-negotiation.html

---

> Veja mais detalhes sobre negociação de conteudo em [[Negociação de Conteúdo HTTP]]

Provendo diferentes formatos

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

Se preferir o formato XML:

```
GET /foobar HTTP/1.1
Host: localhost:9000
Accept: application/xml,text/xml,application/json;q=0.9
Connection: Keep-Alive
```

Se preferir o formato JSON:

```
GET /foobar HTTP/1.1
Host: localhost:9000
Accept: application/json,application/xml;q=0.9
Connection: Keep-Alive
```
