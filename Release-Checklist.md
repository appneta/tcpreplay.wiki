* Test performance on minimum Linux and OS X
* Compile and crosscompile on ARM
* Update CHANGELOG
* Merge all to master and checkout master
* Clone to a clean directory `git clone git@github.com:appneta/tcpreplay.git`
* `./autogen.sh`
* `./configure --with-netmap=/home/fklassen/git/netmap/ --enable-local-libopts`
* `make version`
* `make clean`
* `make dist-gzip`
* 'git tag -u tcpreplay@appneta.com v4.x.x -m "4.x.x"
* Upload tar ball and PGP signature to Google Drive


