This is the procedure that needs to be carried out to update the public release version on [browscap.org](http://browscap.org/).

### Preparing the build

 * Go to Milestones (https://github.com/browscap/browscap/milestones)
 * Click close on the next release milestone
 * Wait for automatic release GitHub Action
 * Go to Branch settings (https://github.com/browscap/browscap/settings/branches)
 * Note: this step is not usually needed, but worth checking! Change default branch to `6.0.x` (since automatic releases works on bumping MINORS, we rarely bump MINOR version, only PATCH)

### Update the version that Browscap.org offers

Note: it can take a few minutes for Packagist to update its cache before Dependabot picks up the newly released package.

 * Go to the Dependabot Updates page (https://github.com/browscap/browscap-site/network/updates)
 * Click the "last checked" link on the right of `composer.json` (it will take you to the "update logs")
 * Click the "check for updates" button on the top right

Dependabot should pick up the new release, and send a new PR with the update to https://github.com/browscap/browscap-site - merge it, and Heroku will automatically deploy the new release after the CI build completes. Note that CloudFlare cache may need to be purged, but usually this isn't a problem.