* Test performance on minimum Linux and OS X
* Compile and crosscompile on ARM
* Update `CHANGELOG`
* Update version number in `configure.ac`
* Submit pull request, accept and checkout master
* Pull latest code for netmap
* `git clean -dfx`
* `./autogen.sh`
* `./configure --with-netmap=/home/fklassen/git/netmap --enable-local-libopts --enable-quick-tx-example --enable-quick-tx`
* Commit changes
* `git checkout master`
* `git pull origin master`
* `make`
* Test with `sudo make test`
* `sudo make maintainer-clean`
* `./autogen.sh`
* `./configure --with-netmap=/home/fklassen/git/netmap --enable-local-libopts --enable-quick-tx-example --enable-quick-tx`
* `git tag -u tcpreplay@appneta.com v4.x.x -m "4.x.x"`
* `make version`
* `make clean`
* `make`
* `make dist-gzip`
* `make dist-xz`
* Test tarballs on a netmap capable machine
* `gpg -ab -u tcpreplay@appneta.com tcpreplay-4.x.x.tar.gz `
* `gpg -ab -u tcpreplay@appneta.com tcpreplay-4.x.x.tar.xz `
* `git push origin master`
* `git push --tags`
* If this is a beta release
  * Create a pre-release in GitHub and provide CHANGELOG comments
  * Upload tar balls and PGP signatures to the GitHub pre-release
* else if this is a full release
  * upload to SourceForge
  * update [FreeCode](http://freecode.com/projects/tcpreplay)
  * `make docs`
  * copy/paste docs/web/*.html contents to man pages in appneta/appneta.github.io project man pages
* Update [wiki downloads](http://tcpreplay.appneta.com/wiki/installation.html)
* Update [wiki news](http://tcpreplay.appneta.com/wiki/news.html)
* Update [GitHub release notes](https://github.com/appneta/tcpreplay/releases)
* Update [Homebrew tcpreplay.rb](https://github.com/Homebrew/homebrew/tree/master/Library/Formula/tcpreplay.rb) and create a pull request
* Announce to mail list
* Tweet
* Close any related GitHub milestones