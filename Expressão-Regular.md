O método `Inphinit\Routing\Router::parse` é responsável por fazer o "parse" das expressões como `{:[a-z]+:}` para expressões regulares reais `([a-z]+)`, os métodos que fazem uso disto são:


- [`Inphinit\Routing\Route::set`](http://inphinit.github.io/api/Inphinit/Routing/Route.html#method_set)
- [`Inphinit\Experimental\Routing\Group::path`](http://inphinit.github.io/api/Inphinit/Experimental/Routing/Group.html#method_path)
- [`Inphinit\Experimental\Routing\Group::domain`](http://inphinit.github.io/api/Inphinit/Experimental/Routing/Group.html#method_domain)
- [`Inphinit\Experimental\Routing\Rest`](http://inphinit.github.io/api/Inphinit/Experimental/Routing/Rest.html) (sempre que houver os métodos `show`, `edit`, `update` e `destroy` dentro do Controller, veja mais detalhes em [[Usando Rest]])

O valor de cada `(...)` gerado é passa para os argumentos do método chamado no Controller ou para o `\Closure` usado no método `Inphinit\Experimental\Routing\Group::then`

Não é necessário usar `^` no começo e `$` no fim, pois ambos são adicionados automaticamente nos métodos citados, eles só não são adicionados se você usar `Inphinit\Routing\Router::parse` por conta própria

### Exemplos de uso

Expressão                   | Convertido em                 | Exemplos que correspondem
---                         | ---                           | ---
`/foo/{:[a-z]+:}`           | `#^/foo/([a-z]+)$#`           | `/foo/bar`, `/foo/baz`, `/foo/foo`
`/foo{:[a-z]+:}`            | `#^/foo([a-z]+)$#`            | `/foobar`, `/foobaz`, `/foofoo`
`foo.{:[a-z]+:}.com`        | `#^foo\.([a-z]+)\.com$#`      | `foo.bar.com`, `foo.baz.com`, `foo.foo.com`
`{:[a-z]+:}.foo.com`        | `#^([a-z]+)\.foo\.com$#`      | `bar.foo.com`, `baz.foo.com`, `foo.foo.com`
`{:[a-z]:}oo.com`           | `#^([a-z])oo\.com$#`          | `foo.com`, `boo.com`, `ioo.com`
`{:[a-z]+:}.foo.{:[a-z]+:}` | `#^([a-z]+)\.foo\.([a-z]+)$#` | `baz.foo.com`, `baz.foo.org`, `baz.foo.io`

### Exemplos de expressões que podem ser úteis

Expressão                          | Convertido em            | Resulta em
---                                | ---                      | ---
`/foo/{:[^/]+:}`                   | `#^/foo/([^/]+)$#`       | Testa e obtêm qualquer caractere exceto o `/`
`/foo/{:[^/]+:}/`                  | `#^/foo/([^/]+)/$#`      | Testa e obtêm qualquer caractere exceto o `/`, mas deve terminar com `/`
`/user/{:[a-zA-Z][a-zA-Z\d_\-]+:}` | `#^/user/([a-zA-Z][a-zA-Z\d_\-]+)$#` | Testa e obtêm um possível nome de usuário que comece com letras de A a Z em case-sensitive
`/foo/{:[^/]+:}{:/\|:}`            | `#^/foo/([^/]+)(/\|)$#`   | O `/` no final é opcional
`/usuario/{:\d+:}`                 | `#^/usuario/(\d+)$#`      | Testa se o argumento é um numero e passa este numero para o argumento do Controller ou do `then()`

## Obtendo o resultado

Você pode obter o resultado correspondente (match) através do método do Controller, por exemplo:

- Rota:

  ```php
  Route::set('ANY', '/produto/{:\d+:}/{:[a-z\d_.\-]+:}', 'Loja:produto');
  ```

- `./system/application/Controller/Loja.php`

  ```php
  <?php
  namespace Controller;

  class Loja
  {
      public function produto($id, $nome)
      {
          return 'Id: ' . $id . ' - Nome: ' . $nome;
      }
  }
  ```

No método `then` também é possível obter estes resultados da expressão regular, por exemplo um sub-domínio:

```php
Group::create()->domain('{:[a-z0-9]+:}.exemplo.com')->then(function($subdominio) {
    var_dump($subdominio);
});
```

**Nota:** o método `path()` não envia o resultado para o `then` e sim para as rotas dentro de `then`, então nos argumentos do `then` não irá receber o valor:

```php
Group::create()
          ->path('/{:[a-z0-9]+:}/')
          ->then(function($a) { //Esse argumento/variável será indefinido

          });
```

Mas assim que você colocar uma rota dentro do `then` poderá fazer como no primeiro exemplo, então isto:

```php
use Inphinit\App;
use Inphinit\Routing\Route;
use Inphinit\Experimental\Routing\Group;

Group::create()
          ->path('/usuario/{:[a-z0-9]+:}/')
          ->then(function() {
              Route::set('ANY', '/', 'Usuario:index');
              Route::set('ANY', '/sobre', 'Usuario:sobre');
              Route::set('ANY', '/perfil', 'Usuario:perfil');
          });
```

Será o mesmo que:

```php
use Inphinit\App;
use Inphinit\Routing\Route;

Route::set('ANY', '/usuario/{:[a-z0-9]+:}/', 'Usuario:index');
Route::set('ANY', '/usuario/{:[a-z0-9]+:}/sobre', 'Usuario:sobre');
Route::set('ANY', '/usuario/{:[a-z0-9]+:}/perfil', 'Usuario:perfil');
```
