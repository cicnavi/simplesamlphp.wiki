Here you will find all information about packaging, distributing or developing SimpleSAMLphp.

## New releases

In order to release a new version of SimpleSAMLphp, please follow these steps:

1. Checkout the whole [git repository](https://github.com/simplesamlphp/simplesamlphp).

`% git clone https://github.com/simplesamlphp/simplesamlphp`

or update an existing one:

```
% git fetch origin
% git pull master
```

2. If you are releasing a **major version** (e.g.: X.Y), then you need to create a _new branch_ first:

`% git checkout -b simplesamlphp-X.Y`

Then push the new branch to the remote repository:

`% git push -u origin simplesamlphp-X.Y`

Remember to add a new _upgrade notes_ document for the new branch if needed, and refer to it in the `docs/index.md` document.

If you are releasing a **minor version** (e.g.: X.Y.Z), then proceed to the next step directly.

3. Make sure you are in the appropriate branch corresponding to the latest major version:

`% git checkout simplesamlphp-X.Y`

4. Write the version in the code. Edit the `lib/SimpleSAML/Configuration.php` file and set the new **version number**:

`% vim lib/SimpleSAML/Configuration.php`
```php
    /**
     * Retrieve the current version of SimpleSAMLphp.
     *
     * @return string
     */
    public function getVersion()
    {
        return 'X.Y.Z';
    }
```

Please note this version number should be something like 0.0.x for major versions. Since you will create a branch for new major versions, and immediately after the first minor version, then you can directly set the version you are going to release (e.g.: 1.2.3 or 1.2.0-rc1 for _release candidates_).

Do the same for the RPM specfile in `extra/simplesamlphp.spec`.

Now you have to commit the change and push it to the repository:

```
% git commit -m "Setting version number to X.Y"
% git push origin
```

Update also the `composer.json` file to claim the correct version:

```
    "version": "vX.Y.Z",
```

and commit it:

```
% git commit -m "Update the version in composer"
% git push origin
```

5. Update the release date in the _simplesamlphp-changelog.txt_ in the **master** branch and in the appropriate **branch** corresponding with this major version.

6. Create a new tag with the version number, named `vX.Y.Z`. If you are releasing a _pre-release_, use `v.X.Y.0-rcN`. To create a new stable release from the latest stable version (the branch you just checked out), not the _master_.

`% git tag -s -a vX.Y.Z -m 'Releasing version X.Y.Z'`

Note the `-s` flag in the command. It is used to **sign the tag with PGP**, which is useful for others to verify it was you who made this release. You will need PGP (or GnuPG) properly configured to sign the tag.

After you are done, make sure you push the tag to the repository:

`% git push origin vX.Y.Z`

If this is a _pre-release_, remember to use the `vX.Y.0-rcN` syntax for the version number.

7. If this is a new major version, remember to **update the website** to point the _stable_ link to this new version.

8. Now you are ready to build a new release. Go back to the SimpleSAMLphp directory and run:

`% bin/build-release.sh X.Y.Z`

This will leave a _tar.gz_ package in `/tmp/`.

9. Compute the _SHA256_ hash of the package:

`% shasum -a 256 simplesamlphp-X.Y.Z.tar.gz`

10. Upload the package to github. Go to the project page and proceed to [releases](https://github.com/simplesamlphp/simplesamlphp/releases). There you can edit releases associated with tags. Edit the tag you just created, give it a proper name and description as with the other releases there, **including the digest** (remember to follow the _SHA256 checksum: \`digest\`_ format), and attach the package. The website will be updated automatically.

11. Make an announcement to the simplesamlphp and simplesamlphp-announce mailing lists.