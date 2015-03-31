This page attempts to explain the process used for releasing SeedStack Java components. They are released on Maven Central through the Sonatype staging repository. The release is done on a developer computer with Internet access. You need to have write access to the component official GitHub repository (except in offline mode) and a Sonatype account with publication rights to the `org.seedstack` group.

# Prepare the environment (first-time only)

There are some prerequisite to release a Java component on your computer. The following actions needs to be done only one time on any computer used for the release:

* Be sure to have a stable Internet access,
* Have the latest JDK supported by SeedStack installed,
* Have the latest version of Maven installed,
* Have GnuPG installed with your personal key installed and trusted (this key must also be published on a public GPG server),
* Have a working SSH access to the component GitHub repository.
* Have a `<server>` with the `sonatype-nexus-staging` id configured with your Sonatype credentials in your `settings.xml`:

```
<server>
    <id>sonatype-nexus-staging</id>
    <username>YOUR_SONATYPE_USERNAME</username>
    <password>YOUR_SONATYPE_PASSWORD</password>
</server>
```

# Prepare the release

## Sync your local repository

Go to the local git repository of the component you want to release and perform the following steps:

Ensure that you don't have any pending changes:

    git status

If you have any, stash them for now:

    git stash

Ensure that you are fully synced with the official repository master branch:

    git pull --ff-only upstream master:master

The Maven release plugin uses the local branch name to do the release so be sure to be on master:

    git checkout master

## Check the version

Ensure that the component version is really what you want to release. If not, update its version:

    mvn versions:set -DnewVersion=x.y.z-SNAPSHOT

Inspect the result and if everythings'ok run:

    mvn versions:commit

If needed, commit changes to git and push it to the official repository: 
    
    git commit -a -m "Updated version to x.y.z.SNAPSHOT for release"
    git push upstream master

## Clean the local repository

Optionally delete all `org.seedstack` artifacts installed in the local repository of your computer. This will ensure that they will be freshly re-downloaded. You can skip this action if you are confident that SeedStack locally installed artifacts are up-to-date.

## Check the build

Be sure to not have any snapshot dependency in the project. If you do, update them and commit/push the result to the official repository. To avoid any surprise during the release, check that the [Travis-CI](https://travis-ci.org/repositories) for the latest commit is green. Additionally, you may execute a full local build of the component to ensure that everything works with your local installation:

    mvn clean install

# Perform the release

If you have carefully done all the preparation steps, it's now time to effectively start the release:

    mvn release:prepare

It will ask for the version you want to release, the name of the tag and the new version after the release. Keep the defaults by pressing enter for each question. You will also need to enter your GPG key passphrase at the beginning of the process.

If everything went OK, proceed to perform the release:

    mvn release:perform

# If something goes wrong

The process is quite complex and can go wrong at various points:

If you have an error during the preparation checks, just correct the problem and move on. 

If you have an error during the effective release, first rollback the maven plugin changes:

    mvn release:rollback

You will also need to carefully reset the changes done by the maven plugin if any (check with `git log`):

    git reset --hard hash-of-the-last-commit-before-release
    git push --force upstream master

**Be careful with these commands, they can destroy the whole repository if not mastered.** 

You may also need to destroy the tag (check with `git tag`):

    git tag -d name-of-the-release-tag
    git push upstream :refs/tags/name-of-the-release-tag

You can then correct the problem and try again.

# Release without GitHub

If GitHub is not available or you don't want to automatically push changes to the official repository, please add the following flags to the Maven release plugin command lines:

    mvn release:prepare -DpushChanges=false -DlocalCheckout=true
    mvn release:perform -DpushChanges=false -DlocalCheckout=true

You may push the changes later manually to the official repository (be sure to also push the tag with the `--tags` option). You will still need Internet access for the perform step because the artifacts must be uploaded to Sonatype.

# Finalize the release on Sonatype

Login to https://oss.sonatype.org with your credentials and inspect the staging repositories. You will see a staging repository identified with `org.seedstack` with a date and IP address corresponding to your successful release. You can inspect its contents. If you are satisfied with them, close the repository. It will execute a number of checks. If everything's ok, the repository will be closed and the release will be available on the Sonatype staging repository. 

When a repository is successfully closed it is available for development, provided that your project POM contains an explicit reference to the staging repository. To release it on Maven Central, you need to select the closed repository and click "Release". It will hit Maven Central approximately 10 minutes after and will be searchable approximately 2 hours after.

If you are not satisfied with the staging repository content, you can drop it at any time. After being released to Maven Central, consider the contents of the repository to be publicly available forever, so double-check everything.