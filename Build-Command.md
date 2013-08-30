The build command is very straightforward to use. Simply run:

```bash
$ bin/browscap build [version]
```

You should see output like this:

```bash
$ bin/browscap build 5020-test
Processing file ./resources/user-agents/palm-web.json ...
Processing file ./resources/user-agents/chromium-30-0.json ...
Processing file ./resources/user-agents/mozilla-1-5.json ...
...
Processing file ./resources/user-agents/iron-10-0.json ...
Processing file ./resources/user-agents/opera-12-12.json ...
Generating browscapTest_asp_full.ini [ASP/FULL]
Generating browscapTest_php_full.ini [PHP/FULL]
Generating browscapTest_asp.ini [ASP]
Generating browscapTest_php.ini [PHP]
All done.
$
```

As you might expect, this will overwrite any existing files in the build directory.