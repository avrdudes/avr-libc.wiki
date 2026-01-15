# Versioning

AVR-LibC uses a two-dot version numbering.

* Leftmost major version number is bumped if the API changes in incompatible ways.
* Middle minor version number is bumped for each new main release.
* Rightmost revision number is only bumped if there is a need for urgent bugfixes upon a previous dot-zero main release.

# Release procedure

## Prepare the release

### Update version info

*  `configure.ac`:
  * blank out `avr_libc_revision_suffix` (minor version should have been bumped already)
  * bump `avr_libc_reldate`
*  `NEWS.md` – "changes since <oldvers>" => "changes in <newvers>", bump release
*  `git commit -a`

<h2>Run autotools build</h2>

* `./bootstrap`
* `./configure --build=$(./config.guess) --host=avr --enable-doc` – also prepare for docs
* `make distcheck` – on *BSD, use GNU make
* result: `avr-libc-`_version_`.tar.bz2`

<h2>Build docs</h2>

*  `cd doc/api`
*  `make` – on *BSD, use GNU make
*  result: `avr-libc-user-manual-_version_.pdf`, `avr-libc-user-manual-_version_/`
*  keep them somewhere for later

<h1>2. Do the release</h2>

If all went well so far:

<h2>Tag and push it</h2>

* `git tag avr-libc-`_newvers_-release (use underscores between numbers)
* `git push; git push --tags`

<h2>Verify and sign the release archives</h2>

* `gpg --sign --detach` for the source archive (`.tar.bz2`)

<h2>Upload</h2>

* go to Github "code" page
* press "Create a new release"
* select appropriate tag
* set title to "AVR-LibC _newvers_ released"
* a bit of description
* select the release tarball and GPG signature for uploading
* publish release
* Github also adds "Source code" archives, based on the tag chosen

<h1>3. Post-release actions</h1>

<h2>Update version info for post-release</h2>

* `configure.ac`
  * set `avr_libc_revision_suffix` to `git`
  * bump `avr_libc_reldate` again
  * bump `avr_libc_minor`
* `NEWS.md`: add template lines for "changes since <newvers>"
* `git commit -a`
* `git push`

<h2>Update docs</h2>

Official documentation is located on Github pages, and automatically updated
there from a branch named `onlinedocs`.

* `git checkout onlinedocs`
* `git merge main`
* `cp LICENSE docs/LICENSE.txt && git add docs/LICENSE.txt`
* `cd doc/api; tar -cjf avr-libc-user-manual-`_version_`.tar.bz2 avr-libc-user-manual-`_version_`; cd ../..`
* `cp doc/api/avr-libc-user-manual-`_version_`.tar.bz2 docs`
* `cp doc/api/avr-libc-user-manual-`_version_`.pdf docs`
* `cd docs; tar xf avr-libc-user-manual-`_version_`.tar.bz2; cd ..`
* `git add -f docs/avr-libc-user-manual-`_version_`*`
* `$EDITOR docs/index.html` – include new documentation, update link target of "Most recent" entry
* `git add docs/index.html; git commit; git push`
* `git checkout main` – just don't forget to switch away from the docs branch

As a git aside, you can use a git worktree for the `onlinedocs` branch when you don't want to switch branches back and forth. In the top git folder (where `.git` lives), run:
```
git fetch <repo> <branch>
git branch <branch> FETCH_HEAD
git worktree add ../<dirname> <branch>
```
and do all work on `<branch>` in folder `../<dirname>`. When you don't need the worktree any more:
```
git worktree remove ../<dirname>
```
In order to update, run git commands in `../<dirname>` as usual:
```
git pull <repo> <branch>
```

