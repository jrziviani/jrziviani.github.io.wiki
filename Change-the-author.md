# Howto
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
