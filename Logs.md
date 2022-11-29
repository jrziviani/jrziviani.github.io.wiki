# Git Difftool
* Same as diff, but opens changes via difftool that you have configured `-d` tells it to open it in a directory mode, instead of having to open each file one at a time.

```Shell
$ git difftool -d
```
* See only changes made in the current branch (compared to master branch). Helpful when working on a stand alone branch for a while.

```Shell
$ git difftool -d master..
```
* See only the file names that has changed in current branch.

```Shell
$ git diff --no-commit-id --name-only --no-merges origin/master...
```
* Similar to above, but see statistics on what files have changed and how

```Shell
$ git diff --stat #Your diff condition
```
# Git Log
* Pretty commit view, you can customize it as much as you want. Just google it :)

```Shell
$ git log --pretty=format:"%h %s" --graph
```
* See what you worked on in the past week

```Shell
$ git log --author='Ziviani' --after={1.week.ago} --pretty=oneline --abbrev-commit
```
* See only changes made on this branch (assuming it was branched form master branch)

```Shell
$ git log --no-merges master..
```
