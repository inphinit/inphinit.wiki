> **Note:** This documentation covers Inphinit 1.0. For the 2.1 documentation, visit: https://inphinit.github.io/en/docs/experimental/storage.html

## [Inphinit\File class](http://inphinit.github.io/api/Inphinit/File.html)

This class is a "Helper" for check files

### Case-sensitive file names

Checking case-sensitive if file exists (for improve portability from Windows to Unix-like), for

```php
File::exists(INPHINIT_PATH . 'main.php'); //Return true
File::exists(INPHINIT_PATH . 'MAIN.php'); //Return false
File::exists(INPHINIT_PATH . 'Main.php'); //Return false
File::exists(INPHINIT_PATH . 'main.PHP'); //Return false
File::exists(INPHINIT_PATH . 'MAIN.PHP'); //Return false
```

Using `file_exists` in Windows:

```php
file_exists(INPHINIT_PATH . 'main.php'); //Return true
file_exists(INPHINIT_PATH . 'MAIN.php'); //Return true
file_exists(INPHINIT_PATH . 'Main.php'); //Return true
file_exists(INPHINIT_PATH . 'main.PHP'); //Return true
file_exists(INPHINIT_PATH . 'MAIN.PHP'); //Return true
```

If you move your project to a linux server you will have trouble developing using `file_exists` as it is very easy to get confused when the development environment is case-insensitive

### Get permission from file or dir

Return octal or full permission from file or dir (not work in Windows), usage:

```php
File::permission(INPHINIT_PATH . 'main.php'); //Returns octal format, like: 0777
File::permission(INPHINIT_PATH . 'main.php', true); //Returns symbolic format, like: urwxrwxrwx
```

### Get mime-type from file

Equivalent to `finfo_open(FILEINFO_MIME_TYPE)` or `mime_content_type`, usage:

```php
File::mime(INPHINIT_PATH . 'main.php');
```

### Show file in output

Show file in output using `flush()` for big files

```php
File::output('bigfile.iso');
```

"Limit download" in microseconds (a microsecond is one millionth of a second)

```php
File::output('bigfile.iso', 102400, 5000);
```

Using `Inphinit\Http\Response::download`, example:

```php
<?php
namespace Controller;

use Inphinit\Http\Response;

class Examples
{
    public function foo()
    {
        Response::download('foo-example.iso'); //Force download, the argument in method is download name

        App::on('ready', function () {
            File::output('c:/Users/Inphinit/bigfile.iso');
        });
    }
}
```

## [Inphinit\Storage class](http://inphinit.github.io/api/Inphinit/Storage.html)

This class is used for manipulate files and folders in `./system/storage` folder

Get full path:

```php
Storage::path(); //Return like this: /var/www/project1/system/storage/
```

Resolve relative path:

```php
//Return like this /var/www/project1/system/storage/hello.txt
Storage::resolve('hello.txt');

//Return like this /var/www/project1/system/storage/foo/bar/1/2/hello.txt
Storage::resolve('foo/bar/baz/../1/2/3/../hello.txt');
```

Create files in storage folder:

```php
Storage::put('foo.txt'); //Create an empty file
Storage::put('baz.txt', 'Hello, world'); //Create a file and write "Hello, world" string in file
```

Remove files in storage folder, if file exists and can is removed return `true`, otherwise return `false`:

```php
Storage::remove('foo.txt');
Storage::remove('log/baz.txt');
```

Create files in log folder:

```php
Storage::log('foo.txt'); //Create an empty file
Storage::log('baz.txt', 'Hello, world'); //Create a file and write "Hello, world" string in file
```

Create a temporary file:

```php
//Create an empty file and return like this: /var/www/project1/system/storage/tmp/~59o6hm8cp541.tmp
Storage::temp();

//Create a temporary file and "Hello, world" string in file
Storage::temp('Hello, world');
```

Compares the files by the last modification date with `appdata_expires` in `./application/Config/config.php` and removes those who have already passed the lifetime limit.

```php
Storage::autoclean();
```

Clean other folders

```php
Storage::autoclean('session'); //Clear ./system/storage/session/ folder
Storage::autoclean('foo/bar'); //Clear ./system/storage/foo/bar/ folder
```

Custom lifetime

```php
//Clear files in ./system/storage/foo/bar/ that do not receive modifications for more than an hour
Storage::autoclean('foo/bar', 3600);
```

### Create and remove folders

Creating directories in `./storage` folder:

```php
Storage::createFolder('foo'); //Create foo folder
Storage::createFolder('foo/bar/baz'); //Create recursive folders
```

> All folders and files in storage folder using 0600 permission

Removing a folder and your contents, for example remove `./bar/` folder and your content, but don't remove `./foo/`:

```php
Storage::removeFolder('foo/baz'); //Delete all contents from ./baz and after remove ./baz folder
```
