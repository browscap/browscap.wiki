This is the procedure that needs to be carried out to update the public release version on [browscap.org](http://browscap.org/).

### Preparing the build
To do a release, first generate and test browscap.ini files using the [Browscap tool](https://github.com/browscap/browscap). Make sure they work :).

When you are happy, increment the build number in [the BUILD_NUMBER file](https://github.com/browscap/browscap/blob/master/BUILD_NUMBER). This is an important step, but is temporary until Compomser supports SemVer 2.0.0 (see [issue #27](https://github.com/browscap/browscap/issues/27)). In the future, we will use SemVer 2.0.0 build numbers.

Create & push a signed tag for the build number, e.g.:

```bash
$ git push
$ git tag -s 6007 -m "Build 6007"
$ git push --tags
```

### Update the version that Browscap.org offers
Once happy, check out the latest [browscap/browscap-site](https://github.com/browscap/browscap-site), edit `composer.json` file to point to the correct tag (e.g. `dev-master#d55e759`) and run `hhvm /usr/local/bin/composer up browscap/browscap` to update the version. This will update the composer.lock with the appropriate version. When you do this, you should see something like this:

```bash
$ hhvm /usr/local/bin/composer up browscap/browscap
Loading composer repositories with package information
Updating dependencies (including require-dev)
  - Updating browscap/browscap dev-master (2f8109c => d55e759)
    Checking out d55e759

  - Updating browscap/browscap dev-master (2f8109c => d55e759)
    Checking out d55e759

Writing lock file
Generating autoload files
> BrowscapSite\Tool\ComposerHook::postUpdate
Generating new Browscap build: 6007
  - Creating build folder
  - Log level set to 250
  - Setting up logging
  - Creating writer collection
  - Creating actual build
  - Generating metadata
  - Updating symlink to point to 6007
All done
$
```

Note the additional output starting `Generating new Browscap build` at the end - this is the build being generated and will take some time. Assuming you have the Browscap site set up locally, you should see the new updated version number displayed on your local copy of the Browscap site.

Also note that we *highly* recommend using HHVM to run composer install - it will take about 3-5 minutes with HHVM, but around 30-45 minutes with normal PHP.

### Deploy to Browscap.org

Commit & push this change to master if you have permissions (or create a PR if not). Once the changes are merged into master, you'll need to get the site deployed. The following process should be followed to deploy the site (if you have access to the server):

```bash
$ git pull
$ hhvm /usr/local/bin/composer install --optimize-autoloader --no-dev
```

The composer install process will take a very long time as once dependencies are installed, the build itself is generated automatically according to the BUILD_NUMBER file in [browscap/browscap](https://github.com/browscap/browscap).

Once updated, you'll need to restart Apache and Varnish:

```bash
$ sudo service apache2 reload
$ sudo service varnish reload
```

Also you may need to clear the [CloudFlare cache](https://www.cloudflare.com/a/overview/browscap.org).

It is then recommended to re-initialise the UA lookup tool. First, `cd .cache && rm *` then run any search - it will take a short while to download the browscap.ini and re-cache the file.

The Travis-CI cache should also be cleared on https://travis-ci.org/browscap/browscap-php/caches