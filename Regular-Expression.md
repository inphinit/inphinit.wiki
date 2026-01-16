> **Note:** This documentation covers Inphinit 1.0. For the 2.1 documentation, visit: https://inphinit.github.io/en/docs/routing/#route-and-scopes-with-url-patterns

The [`Inphinit\Regex::parse`](http://inphinit.github.io/api/Inphinit/Regex.html#method_parse) method is responsible for parse the expressions like `{:[a-z]+:}` to regular expressions like `([a-z]+)`, methods use this are:

- [`Inphinit\Routing\Route::set`](http://inphinit.github.io/api/Inphinit/Routing/Route.html#method_set)
- [`Inphinit\Experimental\Routing\Group::path`](http://inphinit.github.io/api/Inphinit/Experimental/Routing/Group.html#method_path)
- [`Inphinit\Experimental\Routing\Group::domain`](http://inphinit.github.io/api/Inphinit/Experimental/Routing/Group.html#method_domain)
- [`Inphinit\Experimental\Routing\Rest`](http://inphinit.github.io/api/Inphinit/Experimental/Routing/Rest.html) (whenever there are methods: `show`, `edit`, `update` e `destroy` in your Controller, see more details in [[Rest]])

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

Expression              | Converted to              | Results in
---                     | ---                       | ---
`/foo/{:[^/]+:}`        | `#^/foo/([^/]+)$#`        | Match and gets any character except the `/`
`/foo/{:[^/]+:}/`       | `#^/foo/([^/]+)/$#`       | Match and gets any character except the `/`, but should end with `\`
`/user/{:[a-zA-Z]\w+:}` | `#^/user/([a-zA-Z]\w+)$#` | Match and gets a possible *username* that begins with letters from A to Z in case-sensitive
`/foo/{:[^/]+:}{:/?:}`  | `#^/foo/([^/]+)(/?)$#`    | `/` in end string is optional
`/usuario/{:\d+:}`      | `#^/usuario/(\d+)$#`      | Match whether the argument is a number and passes this number to the *Controller* or `then()`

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
Group::create()->domain('{:[a-z0-9]+:}.example.com')->then(function ($subdomain) {
    var_dump($subdomain);
});
```
