# GIT Server
* https://github.com/gcc-mirror/gcc.git

# Debugging
```Bash
$ gcc test.c -o test -fdump-rtl-all
$ gcc test.c -o test -fdump-tree-all
```

# PowerPC
* PowerPC file is [gcc tree]/gcc/config/rs6000/rs6000.md

# Relevant links
* [setbc commit](https://github.com/gcc-mirror/gcc/commit/98329e3f5b85acc50d08c3f0680a30f6e728c033)
* [setbc review](https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg214090.html)
* [setbc review II](https://reviews.llvm.org/D86252)