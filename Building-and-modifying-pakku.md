GNU autools are not used, the Makefile is custom written. Typical commands for building, modifying and rebuilding:<br/>
`~$ mkdir /tmp/testdir`<br/>
`~$ cd /tmp/testdir`<br/>
`/tmp/testdir$ git clone https://aur.archlinux.org/pakku-git.git`<br/>
`/tmp/testdir$ cd pakku-git/`<br/>
`/tmp/testdir/pakku-git$ makepkg -so`<br/>
(fetch and prepare source but don't build it)<br/>
`/tmp/testdir/pakku-git$ makepkg -e`<br/>
(build)<br/>
`/tmp/testdir/pakku-git$ makepkg -ef`<br/>
(do an incremental build and overwrite first package)<br/>
`/tmp/testdir/pakku-git$ rm -r src/pakku/src/pakku src/pakku/lib/tools src/nimcache/`<br/>
`/tmp/testdir/pakku-git$ makepkg -ef`<br/>
(force a full rebuild)<br/>
`/tmp/testdir/pakku-git$ pakku -U pakku-git-xyz123`<br/>
(install package for testing)<br/>

After makepkg -so, open new terminal / tab:<br/>
`/tmp/testdir/pakku-git$ cd src/pakku/`<br/>
Perform modifications as desired, then build and test. Incremental builds seem to usually work in most cases except for some things e.g. changes in Makefile.