The `Inphinit\Routing\Router::parse` method is responsible for parse the expressions like `{:[a-z]+:}` to regular expressions like `([a-z]+)`, methods use this are:

- [`Inphinit\Routing\Route::set`](http://inphinit.github.io/api/Inphinit/Routing/Route.html#method_set)
- [`Inphinit\Experimental\Routing\Group::path`](http://inphinit.github.io/api/Inphinit/Experimental/Routing/Group.html#method_path)
- [`Inphinit\Experimental\Routing\Group::domain`](http://inphinit.github.io/api/Inphinit/Experimental/Routing/Group.html#method_domain)
- [`Inphinit\Experimental\Routing\Rest`](http://inphinit.github.io/api/Inphinit/Experimental/Routing/Rest.html) (whenever there are methods: `show`, `edit`, `update` e `destroy` in your Controller, see more details in [[Rest]])

The value of each `(...)` generated is passed to the method arguments called in the Controller or to `\Closure` used in `Inphinit\Experimental\Routing\Group::then`.

> **Note:** `^` is not necessary at the string beginning and `$` is not necessary at the string end, Routes classes add this automatically, other than using `Inphinit\Routing\Router::parse` on its own.

### Usage example

Expression                  | Converted to                  | Match examples
---                         | ---                           | ---
`/foo/{:[a-z]+:}`           | `#^/foo/([a-z]+)$#`           | `/foo/bar`, `/foo/baz`, `/foo/foo`
`/foo{:[a-z]+:}`            | `#^/foo([a-z]+)$#`            | `/foobar`, `/foobaz`, `/foofoo`
`foo.{:[a-z]+:}.com`        | `#^foo\.([a-z]+)\.com$#`      | `foo.bar.com`, `foo.baz.com`, `foo.foo.com`
`{:[a-z]+:}.foo.com`        | `#^([a-z]+)\.foo\.com$#`      | `bar.foo.com`, `baz.foo.com`, `foo.foo.com`
`{:[a-z]:}oo.com`           | `#^([a-z])oo\.com$#`          | `foo.com`, `boo.com`, `ioo.com`
`{:[a-z]+:}.foo.{:[a-z]+:}` | `#^([a-z]+)\.foo\.([a-z]+)$#` | `baz.foo.com`, `baz.foo.org`, `baz.foo.io`

### Helpful examples

Expression                         | Converted to             | Results in
---                                | ---                      | ---
`/foo/{:[^/]+:}`                   | `#^/foo/([^/]+)$#`       | Match URL path `/`
`/foo/{:[^/]+:}/`                  | `#^/foo/([^/]+)/$#`      | Testa e obtêm qualquer caractere exceto o `/`, mas deve terminar com `/`
`/user/{:[a-zA-Z][a-zA-Z\d_\-]+:}` | `#^/user/([a-zA-Z][a-zA-Z\d_\-]+)$#` | Testa e obtêm um possível nome de usuário que comece com letras de A a Z em case-sensitive
`/foo/{:[^/]+:}{:/\|:}`            | `#^/foo/([^/]+)(/\|)$#`   | O `/` no final é opcional
`/usuario/{:\d+:}`                 | `#^/usuario/(\d+)$#`      | Testa se o argumento é um numero e passa este numero para o argumento do Controller ou do `then()`

## Getting matching results

You can get matched results using method in Controller, example:

- Route:

  ```php
  Route::set('ANY', '/produto/{:\d+:}/{:[a-z\d_.\-]+:}', 'Store:product');
  ```

- `./system/application/Controller/Store.php`

  ```php
  <?php
  namespace Controller;

  class Store
  {
      public function product($id, $name)
      {
          return 'Id: ' . $id . ' - Name: ' . $name;
      }
  }
  ```

Using `then` method it is also possible to obtain these results from the regular expression, for example a sub-domain:

```php
Group::create()->domain('{:[a-z0-9]+:}.example.com')->then(function($subdomain) {
    var_dump($subdomain);
});
```
