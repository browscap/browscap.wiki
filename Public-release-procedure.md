This is the procedure that needs to be carried out to update the public release version on [browscap.org](http://browscap.org/).

### Preparing the build
To do a release, first generate and test browscap.ini files using the [Browscap tool](https://github.com/browscap/browscap). Make sure they work :).

When you are happy, increment the build number in [the BUILD_NUMBER file](https://github.com/browscap/browscap/blob/master/BUILD_NUMBER). This is an important step, but is temporary until Compomser supports SemVer 2.0.0 (see [issue #27](https://github.com/browscap/browscap/issues/27)). In the future, we will use SemVer 2.0.0 build numbers.

Create & push a tag for the build number, e.g.:

```bash
$ git tag -a 5033 -m "Build 5033"
$ git push --tags
```

### Update the version that Browscap.org offers
Once happy, check out the latest [browscap/browscap-site](https://github.com/browscap/browscap-site), edit `composer.json` file to point to the correct tag (e.g. `dev-master#c82de491`) and run `composer up browscap/browscap` to update the version. This will update the composer.lock with the appropriate version. When you do this, you should see something like this:

```bash
$ composer up browscap/browscap
Loading composer repositories with package information
Updating dependencies (including require-dev)
  - Updating browscap/browscap dev-master (8cdb830 => 7900a81)
    Checking out 7900a81a35226bdc3670656be62de6ee0776372f

Writing lock file
Generating autoload files
Generating new Browscap build: 5026
Resource folder: /var/www/browscap-site/vendor/browscap/browscap/resources
Build folder: /var/www/browscap-site/build
Generating full_asp_browscap.ini [ASP/FULL]
Generating full_php_browscap.ini [PHP/FULL]
Generating browscap.ini [ASP]
Generating php_browscap.ini [PHP]
Generating lite_asp_browscap.ini [ASP/LITE]
Generating lite_php_browscap.ini [PHP/LITE]
Generating browscap.xml [XML]
Generating browscap.csv [CSV]
Generating browscap.zip [ZIP]
$
```

Note the `Generating new Browscap build` note at the end. Assuming you have the Browscap site set up locally, you should see the new updated version number displayed on your local copy of the Browscap site.

### Deploy to Browscap.org
**The automated process is currently on hold...**
> Commit & push this change to master if you have permissions (or create a PR if not). The public website at [browscap.org](http://browscap.org/) does a `git pull` followed by a `composer install` every **5 minutes**, and as you have seen above, we have a Composer hook that creates the build for whatever version number is specified in the BUILD file in [browscap/browscap](https://github.com/browscap/browscap).

This is on hold at the moment due to the amount of time it takes to generate the files, so a local generation is performed, and then a .tgz containing the files and updated cache is uploaded to ensure minimal disruption to the production server. I will look into automating this procedure...