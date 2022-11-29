# Editing Author
1. Rebase interactively
```Shell
$ # pass a specific commit
$ git rebase -i <sha1>
$ # use --root include first commit
$ git rebase -i --root
```
2. Edit the commit(s) to be amended
```Shell
edit 3481f77 Initial commit
pick 71a87fa Implement lexical parser

# Rebase 71a87fa onto 92c4511 (2 commands)
...
```
3. Run `git commit --amend` passing the new author
```Shell
$ git commit --amend --author="Jose Ricardo Ziviani <jose@ziviani.net>"
```
  * Edit the commit message (and Signed-off-by) if necessary
```Shell
Initial commit

Signed-off-by: Jose Ricardo Ziviani <jose@ziviani.net>
```
4. Continue and push into the remote repository
```Shell
$ git rebase --continue
$ git log
$ git push origin master --force
```

# Editing Fetched PRs
## Get the Pull Request By IDs
* Example: [Github](https://github.com/openjdk/jdk/pull/1418/commits)
* In the terminal
```Shell
$ git fetch origin pull/1418/head:NewBranch
$ git checkout NewBranch
```

# Diff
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
# Log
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