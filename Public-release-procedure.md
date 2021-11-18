This is the procedure that needs to be carried out to update the public release version on [browscap.org](https://browscap.org/).

## TL;DR

 * Go to Milestones (https://github.com/browscap/browscap/milestones)
 * Click close on the next release milestone

Within ~24h or so (relies on Dependabot to pick up the new release), the new release will be available on [browscap.org](https://browscap.org/).

## More detail...

### Preparing the release

 * Go to Milestones (https://github.com/browscap/browscap/milestones)
 * Click close on the next release milestone

At this point, [laminas/automatic-releases](https://github.com/laminas/automatic-releases/) action will perform all the necessary steps to create the new release.

**Note: this step will only be needed after the first minor or major version release, because we usually only bump PATCH versions!**

 * Go to Branch settings (https://github.com/browscap/browscap/settings/branches)
 * Change default branch to `6.0.x` (since automatic releases works on bumping MINORS, we rarely bump MINOR version, only PATCH)

### Update the version that Browscap.org offers

This is now automatic! Within ~24h, Dependabot will notice the new tagged release and update everything as necessary.

Dependabot checks for dependency updates daily, and on the next check will pick up the release eventually. Once it does, it will create a merge request, which - upon a successful build - should automatically be merged. Heroku will automatically deploy the updated site then. Once deployment succeeds, another GitHub action will run to clear the Cloudflare cache.

#### Force check for new tag

If you want Dependabot to check _before_ the next daily schedule, you can:

 * Go to the Dependabot Updates page (https://github.com/browscap/browscap-site/network/updates)
 * Click the "last checked" link on the right of `composer.json` (it will take you to the "update logs")
 * Click the "check for updates" button on the top right

Dependabot should pick up the new release, and the rest of the automated process should continue as normal.