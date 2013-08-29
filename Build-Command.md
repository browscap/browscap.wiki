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
Generating browscap.ini
All done.
$
```

As you might expect, this will overwrite any existing files in the build directory.