Browscap is provided in several different formats, the most commonly used is the INI format.

# PHP
### Using [browscap/browscap-php](https://github.com/browscap/browscap-php)
> **This is an officially supported method of loading the files**

This package is based on [GaretJax/phpbrowscap](https://github.com/GaretJax/phpbrowscap), but is maintained by the official Browscap team. It is an officially supported method of loading the files (we do not support GaretJax's version, although we sometimes contribute changes back). This method of using Browscap allows you to both download and parse the file using one package.

### Using [get_browser()](http://www.php.net/manual/en/function.get-browser.php)
PHP actually has a built-in method of parsing the browscap.ini file. However, for this method you must manually download the correct browscap.ini (any of the PHP versions) and configure PHP for the correct directory. This might not be possible in a shared host environment, so you might need to look at a userland implementation, e.g. the [browscap/browscap-php](https://github.com/browscap/browscap-php) package.

# ASP
### Using browscap.dll
You can use the browscap.dll (MSWC.BrowserType component) to parse the INI file in ASP.

# C#
There are no known methods to load the INI file in C# at the moment. A [feature request](https://github.com/browscap/browscap/issues/203) is open to implement this however.

# Pascal
### Udo Schmal's Pascal Class
A contributor, Udo Schmal created a class for loading the files using Pascal. More info can be found at [http://www.gocher.me/browscap](http://www.gocher.me/browscap) (in German).

### Udo Schmal's Apache Module
Gocher also created an Apache module written in Pascal that loads the browscap.ini files. More info can be found at [http://www.gocher.me/browscap-apache-module](http://www.gocher.me/browscap-apache-module) (in German).