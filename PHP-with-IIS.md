> **Note:** This documentation covers Inphinit 1.0. For the 2.1 documentation, visit: https://inphinit.github.io/en/docs/web-servers/iis.html

- [IIS (WebPlatform)](#webplatforminstaller)
- [IIS Express](#iis-express)

## WebPlatformInstaller

### Download

Download WebPlatformInstaller:

- https://www.microsoft.com/web/downloads/platform.aspx

### IIS installing

- Select IIS-Webserver:

   ![WebPlatform IIS-Webserver](assets/pt/iis-webserver.png)

- Type "php" and install the desired versions except Express, for example:

   ![WebPlatform php](assets/pt/php.png)

- After type "rewrite":

   ![Rewrite](assets/pt/url-rewrite.png)

### After istall

Once installed type this in the <kbd>run</kbd>: `%SYSTEMROOT%\inetpub\wwwroot` and can install Inphinit inside it, being a folder or directly in the `wwwroot` folder.

If you notice a message like this:

![PHP is not enabled register new PHP version to enable PHP via FastCGI](assets/pt/php-is-not-enabled-register-new-version-fastcgi.png)

Then click on `Register new PHP version` and navigate to the folder where you installed PHP, after selecting it should look like this:

![PHP WebPlatformInstaller](assets/pt/php-webplatforminstaller.png)

-------

## IIS Express

### Download

- IIS Express: https://www.microsoft.com/en-US/download/details.aspx?id=48264
- PHP Windows: http://windows.php.net/download/

### IIS Express installing with PHP

Install PHP in a folder like `C:\php`

Replace `fullPath='"C:\php\php-cgi.exe"'` and `scriptProcessor='"C:\php\php-cgi.exe"` by path that installed.

If you have installed the IIS x64:

```
cd C:\Program Files\IIS Express\
```

If you have installed the IIS x86:

```
cd C:\Program Files (x86)\IIS Express\
```

After type this in cmd or run:

```
appcmd set config /section:system.webServer/fastCGI /+[fullPath='"C:\php\php-cgi.exe"']
appcmd set config /section:system.webServer/handlers /+[name='PHP_via_FastCGI',path='*.php',verb='*',modules='FastCgiModule',scriptProcessor='"C:\php\php-cgi.exe"',resourceType='Unspecified']
```

### Editing applicationhost.config file

If you have repeated entries as for the `PHP_via_FastCGI`

```
cd %userprofile%\Documents\IISExpress\config
notepad.exe applicationhost.config
```

Or using SublimeText or notepad++ or another file editor, select <kbd>File</kbd> > <kbd>Open File</kbd> and type in input:

```
%userprofile%\Documents\IISExpress\config\applicationhost.config
```

And search by repetitions:

```xml
<add name="PHP_via_FastCGI" path="*.php"
```
