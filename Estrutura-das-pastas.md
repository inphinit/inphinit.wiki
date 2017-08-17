> **Nota:** Algumas páginas ainda não puderam ser traduzidas completamente, mas você pode colaborar clicando no botão <kbd>Edit</kbd> que fica na parte superior

A estrutura das pastas no projeto são algo como:

```
├───index.php
└───system
    ├───application
    │   ├───Config
    │   ├───Controller
    │   ├───Model
    │   └───View
    ├───boot
    └───vendor
```

- `index.php` contem as constantes globais para configurar o `start.php`
- `system` contem toda a estrutura da sua aplicação
- `application` contem:
  - `Controller` contem seus Controllers, que são usados pelas rotas e pelo namespace `\Controller`
  - `Config` contem seus arquivos de configurações, você pode usar o [`Inphinit\Inphinit\App::config`](http://inphinit.github.io/api/Inphinit/App.html#method_config) para carregar esses arquivos na aplicação
  - `Model` contem os seus Models, você necessita adicionar `namespace Model;` nos Models. Apesar do Inphinit não possuir ORM próprio você pode instalar via composer outros ORMs.
  - `View` contem suas Views, para usar uma View pode chamar o método [`Inphinit\Viewing\View::render`](http://inphinit.github.io/api/Inphinit/Viewing/View.html#method_render), mais detalhes em [[Usando Views]]

- `boot` contem:
   - [`importpackages.php`](https://github.com/inphinit/inphinit/blob/master/system/boot/importpackages.php) usado pelo composer para importar o pacotes do composer-autoload para o inphinit-autoload
   - `namespaces.php` armazena o caminho dos pacotes que foram importados pelo [`importpackages.php`](https://github.com/inphinit/inphinit/blob/master/system/boot/importpackages.php), você pode editar este arquivo manualmente se não tiver instalado o inphinit via composer
   - `server.php` usado pelo `server.bat` e `server.sh`
   - `start.php` usado pelo index.php para configurar e iniciar o framework
- `vendor` contém o composer-autoload e os pacotes instalados via composer ou manually (veja `namespaces.php`)
