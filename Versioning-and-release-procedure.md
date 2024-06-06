# Versioning

AVR-LibC uses a two-dot version numbering.

* Leftmost major version number is bumped if the API changes in incompatible ways.
* Middle minor version number is bumped for each new main release.
* Rightmost revision number is only bumped if there is a need for urgent bugfixes upon a previous dot-zero main release.

# Release procedure

## Prepare the release

### Update version info

*  `configure.ac`:
  * comment out `avr_libc_revision_suffix` (minor version should have been bumped already)
  * bump `avr_libc_reldate`
*  `NEWS` – "changes since <oldvers>" => "changes in <newvers>"
*  `git commit -a`

<h2>Run autotools build</h2>

* `./bootstrap`
* `./configure --build=`./config.guess` --host=avr --enable-doc` – also prepare for docs
* `make distcheck` – on *BSD, use GNU make
* result: `avr-libc-`_version_`.tar.gz`

<h2>Build docs</h2>

*  `cd doc/api`
*  `make` – on *BSD, use GNU make
*  result: `avr-libc-user-manual-_version_.pdf`, `avr-libc-user-manual-_version_/`
*  keep them somewhere for later

<h1>2. Do the release</h2>

If all went well so far:

<h2>Tag and push it</h2>

* `git tag avr-libc-`_newvers_-release (use underscores between numbers)
* `git push --tags`
* (Explain here how to upload)

<h1>3. Post-release actions</h1>

<h2>Update version info for post-release</h2>

* `src/configure.ac`
  * reactivate `avr_libc_revision_suffix`
  * bump `avr_libc_reldate` again
* `NEWS`: add template lines for "changes since <newvers>"
* `git commit -a`
* `git push`

<h2>Update docs</h2>

Official documentation is located on Github pages, and automatically updated
there from a branch named `onlinedocs`.

* `git checkout onlinedocs`
* (explain more later)
* `git checkout main` – just don't forget to switch away from the docs branch

<h2>Verify and sign the release archives</h2>

* download source archives (`.tar.gz` and `.zip`) from Github release area
* verify they are correct (unpack, and compare against local tree ...)
* `gpg --sign --detach` for both archives
* include GPG signatures in release assets
