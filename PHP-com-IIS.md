> **Nota:** Esta documentação abrange o Inphinit 1.0. Para a documentação da versão 2.1, visite: https://inphinit.github.io/pt/docs/web-servers/iis.html

- [IIS (WebPlatform)](#webplatforminstaller)
- [IIS Express](#iis-express)

## WebPlatformInstaller

### Download

Faça download do WebPlatformInstaller:

- https://www.microsoft.com/web/downloads/platform.aspx

### Instalando o IIS

- Selecione IIS-Webserver:

   ![WebPlatform IIS-Webserver](assets/pt/iis-webserver.png)

- Digite "php" e instale as versões desejadas exceto Express, por exemplo:

   ![WebPlatform php](assets/pt/php.png)

- E digite "rewrite":

   ![Rewrite](assets/pt/url-rewrite.png)

### Depois de instalar

Depois de instalado digite isto no executar: `%SYSTEMROOT%\inetpub\wwwroot` e pode instalar o Inphinit dentro dela, podendo ser uma pasta ou diretamente na pasta `wwwroot`.

Se você notar uma mensagem assim:

![PHP is not enabled register new PHP version to enable PHP via FastCGI](assets/pt/php-is-not-enabled-register-new-version-fastcgi.png)

Então depois clique em `Register new PHP version` e navegue até a pasta aonde instalou o PHP, depois de selecionar deve ficar assim:

![PHP WebPlatformInstaller](assets/pt/php-webplatforminstaller.png)

-------

## IIS Express

### Download

- IIS Express: https://www.microsoft.com/en-US/download/details.aspx?id=48264
- PHP Windows: http://windows.php.net/download/

### Instalando PHP e IIS Express

Instale o PHP em uma pasta como `C:\php`

Troque `fullPath='"C:\php\php-cgi.exe"'` e `scriptProcessor='"C:\php\php-cgi.exe"` pelo caminho que fez a instalação

Se tiver instalado o IIS x64:

```
cd C:\Program Files\IIS Express\
```

Se tiver instalado o IIS x86:

```
cd C:\Program Files (x86)\IIS Express\
```

Depois digite:

```
appcmd set config /section:system.webServer/fastCGI /+[fullPath='"C:\php\php-cgi.exe"']
appcmd set config /section:system.webServer/handlers /+[name='PHP_via_FastCGI',path='*.php',verb='*',modules='FastCgiModule',scriptProcessor='"C:\php\php-cgi.exe"',resourceType='Unspecified']
```

### Editando o applicationhost.config

Se tiver entradas repetidas como para o `PHP_via_FastCGI`

```
cd %userprofile%\Documents\IISExpress\config
notepad.exe applicationhost.config
```

Ou usando SublimeText ou notepad++ ou outro editor selecione algo como <kbd>File</kbd> > <kbd>Open File</kbd>

```
%userprofile%\Documents\IISExpress\config\applicationhost.config
```

E procure repetidos:

```xml
<add name="PHP_via_FastCGI" path="*.php"
```
