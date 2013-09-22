The build command is very straightforward to use. Simply run:

```bash
$ bin/browscap build [version]
```

You should see output like this:

```bash
$ bin/browscap build 5020-test
Processing file ./resources/user-agents/crawlers/exalead.json ...
Processing file ./resources/user-agents/crawlers/feedhub.json ...
Processing file ./resources/user-agents/crawlers/boitho.json ...
...
Processing file ./resources/user-agents/core/default-browser.json ...
Processing file ./resources/user-agents/core/default-properties.json ...
Generating full_asp_browscap.ini [ASP/FULL]
Generating full_php_browscap.ini [PHP/FULL]
Generating browscap.ini [ASP]
Generating php_browscap.ini [PHP]
All done.
$
```

As you might expect, this will overwrite any existing files in the build directory.