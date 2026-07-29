* Assume Linux OS and you are on the release branch, e.g. 4.6.0
* Test performance on minimum Linux and OS X
* Compile and crosscompile on ARM
* Update `CHANGELOG`
  * remove and squash any `beta-x` sections
  * first row should contain current date and current release version
* Update version number in `configure.ac`
* Submit pull request, accept and checkout master
* `git clean -dfx` (don't forget to back up project files)
* `mkdir -p build && cd build`
* `../autogen.sh`
* `../configure --with-testnic=enp0s5 --enable-asan`
* `make`
* Test with `sudo make test`
* Test with `make check`
* `sudo make maintainer-clean`
* `../autogen.sh`
* `../configure --with-testnic=enp0s5`
* `git tag -u tcpreplay@appneta.com v4.x.x -m "4.x.x"`
* `make version`
* `make clean`
* `make`
* `make dist-gzip`
* `make dist-xz`
* Test tarballs on a netmap capable machine
* `gpg -ab -u tcpreplay@appneta.com tcpreplay-4.x.x.tar.gz `
* `gpg -ab -u tcpreplay@appneta.com tcpreplay-4.x.x.tar.xz `
* Commit changes
* `git push`
* `git push --tags`
* Create PR from release branch to master and `Merge pull request`
* `git checkout master`
* `git pull origin master`
* If this is a beta release
  * Create a pre-release in GitHub and provide CHANGELOG comments
  * Upload tar balls and PGP signatures to the GitHub pre-release
* else if this is a full release
  * upload to SourceForge
  * Refresh the man pages on [appneta/appneta.github.io](https://github.com/appneta/appneta.github.io):
    * from a clean tcpreplay checkout, regenerate `src/*.adoc`: `python3 scripts/autoopts/generate.py`
    * for each binary, render the fragment used by `wiki/<binary>-man.markdown`:
      `asciidoctor -b html5 -s -a sectids -o <binary>.frag.html src/<binary>.adoc`
    * paste the fragment in below that page's front matter (`layout: manpage`), replacing the old one
    * note: `docs/Makefile.am`'s `make docs`/`postweb` groff-based `web/*.html` target is what the man
      pages here used to be copy/pasted from; don't use it for this anymore, it reproduces the old
      double-nested-HTML look the site moved away from
* Verify [wiki downloads](http://tcpreplay.appneta.com/wiki/installation.html) still points at
  [`releases/latest`](https://github.com/appneta/tcpreplay/releases/latest) (it's a static link now,
  shouldn't normally need editing per release)
* Update [GitHub release notes](https://github.com/appneta/tcpreplay/releases)
* Announce to mail list
* Close any related GitHub milestones