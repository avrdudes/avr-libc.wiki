# Prepare the release
## Update version info
* Update `configure.ac`: empty `avr_libc_revision_suffix`, bump release date
* Update `NEWS.md`: "changes since " => "changes in " (and bump version there)
* git add + commit both files
## Check autotools build
* `./bootstrap`
* `rm -rf build && mkdir build && cd build && ../configure --build=$(./config.guess) --host=avr --enable-doc`
* `make distcheck`
* `mkdir /tmp/libc-test; make install DESTDIR=/tmp/libc-test`
* verify all looks great; take especially care about version numbers in documentation
* should have produced a release file `avr-libc-M_N_R.tar.bz2`
# Do the release
If all went OK so far:
* `git tag avr-libc-M_N_R-release`
* `git push --tags`
* GPG sign the release file `gpg --sign --detach avr-libc-M_N_R.tar.bz2`
* go to `https://github.com/avrdudes/avr-libc/releases` "Draft a release"
* collect all relevant information
# Post-release actions
* `NEWS.md` add template lines and "Changes since"
* `git commit -a && git push`
# Update docs
(T.B.D)