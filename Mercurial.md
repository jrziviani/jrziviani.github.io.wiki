# Bookmarks
* Mercurial bookmarks are like Git branches, because they're not stored in the commit. Bookmarks can be either active or inactive and only one bookmark can be active at a given time.

## Listing
```Shell
$ hg bookmarks
no bookmarks set
```

## Creating
```Shell
$ hg bookmark my-tip
$ hg bookmarks
  * my-tip              7348:1a5c9ca2bfd5
```

```Shell
$ hg bookmark -r 7300 hgweb-fix
$ hg bookmarks
  * my-tip                  7348:1a5c9ca2bfd5
    hgweb-fix               7300:591767e6ea7a
$ hg heads -q
7348:1a5c9ca2bfd5
```

## Moving
```Shell
$ hg update hgweb-fix
82 files updated, 0 files merged, 31 files removed, 0 files unresolved
$ hg bookmarks
     my-tip                  7348:1a5c9ca2bfd5
  *  hgweb-fix               7300:591767e6ea7a

$ hg update -c my-tip
$ hg merge hgweb-fix
$ hg commit -m ’Merge hgweb-fix’
$ hg bookmarks
  *  my-tip                  7350:4d3b1ced5c40
     hgweb-fix               7349:ca3fbad32554
$ hg heads -q
7350:4d3b1ced5c40
 
$ hg book -f hgweb-fix
$ hg bookmarks
     my-tip                  7350:4d3b1ced5c40
  *  hgweb-fix               7350:4d3b1ced5c40

$ hg bookmark -d hgweb-fix
$ hg bookmarks
  * my-tip                  7350:3acda44343da
```

## References
* [Tutorial](https://mercurial.aragost.com/kick-start/en/bookmarks/)
* [Official doc](https://www.mercurial-scm.org/wiki/Bookmarks)

# Branches
* Mercurial branches are no like Git. Mercurial has two concepts of branches:
  1. Named Branch - assign persistent symbolic name to branches
  2. Branch - all branches are named. "Unamed" are _default_ branch.
* In OpenJDK I think (#bookmarks) are better than Branches.

## Branching with Clones
* This is interesting. I'll keep a OpenJDK "master record" and derive a development branch from it.
```Shell
$ cd ~/src
$ hg clone jdk_master jdk_power10_enable
```
* We can discard it by simply `rm -fr jdk_power10_enable`.

## References
* [Offical doc](https://www.mercurial-scm.org/wiki/NamedBranches)
* [Guide](https://stevelosh.com/blog/2009/08/a-guide-to-branching-in-mercurial/)

# General
## Revert local changes
* One file can be reverted by using
```Shell
$ hg revert -C FILENAME
$ # -C to avoid creating .orig copy
```
* Multiple files at once
```Shell
$ hg status
M src/hotspot/cpu/ppc/assembler_ppc.hpp
M src/hotspot/cpu/ppc/assembler_ppc.inline.hpp
M src/hotspot/cpu/ppc/ppc.ad
$ hg up -C
3 files updated, 0 files merged, 0 files removed, 0 files unresolved
$ hg status
```

## Squash last commit
* Mercurial doesn't work like git. I think the best to do it is by using `hg strip` command.
```Shell
$ hg strip --keep --rev 59858:52b513ed98fc
```
* All descendents will be stripped too. Then, we only need to commit everything in a single commit.
* Notes: requires `mq` extension.

## Creating Webrev
```Shell
$ ksh webrev.ksh -c JDK-NNNNNNN -r REV
$ # open the zip file and make sure everything is there
$ xdg-open webrev.zip
```