The Inphinit have a low consumption and a great performance, even though they are all written only in PHP (there are frameworks written in C or C++). This is due to the simplicity of how it was written, but at the same time providing the basic features to develop a good project.

You can perform your own tests using tools like [ApacheBench](https://httpd.apache.org/docs/2.4/programs/ab.html) and using a [`memory_get_peak_usage`](http://php.net/manual/en/function.memory-get-peak-usage.php)

Some sample tests:

## Memory peak

Put in `index.php` like this:

```php
<?php
register_shutdown_function(function () {
    echo round(memory_get_peak_usage() / 1024, 2), 'Kb';
});

define('INPHINIT_START', microtime(true));
...
```

Results:

- In development mode + [`Inphinit\Experimental\Debug`](http://inphinit.github.io/api/Inphinit/Experimental/Debug.html) + Controller with View:
  - 441.41Kb
- In Production mode + Controller with View:
  - 385.2Kb
- In development mode + [`Inphinit\Experimental\Debug`](http://inphinit.github.io/api/Inphinit/Experimental/Debug.html) + Controller with `return` (without View):
  - 441.34Kb
- In production mode + Controller with `return` (without View):
  - 364.84Kb

## Requests per second

Tools for test:
- ApacheBench 2.3

Local Machine:
- Intel(R) Core(TM) i5  M 460@ 2.53Ghz
- 7.8 GB RAM
- Windows 7 (64bit)
- Apache/2.4.3 (Win64)
- PHP 5.6.14 (x64)

Command:

```
ab -n 1000 -c 10 http://localhost/inphinit/
```

Results:

- In development mode + [`Inphinit\Experimental\Debug`](http://inphinit.github.io/api/Inphinit/Experimental/Debug.html) + Controller with View:
  - 582.75 rps
- In production mode + Controller with View:
  - 577.50 rps
- In development mode + [`Inphinit\Experimental\Debug`](http://inphinit.github.io/api/Inphinit/Experimental/Debug.html) + Controller with `return` (without View):
  - 582.75 rps
- In production mode + Controller with `return` (without View):
  - 772.32 rps

##### Alternatives to ApacheBench

- http://jperfmeter.sourceforge.net
- https://www.joedog.org/siege-home/
- http://www.acme.com/software/http_load/
- http://jmeter.apache.org
