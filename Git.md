```
# remove a deleted remote branch
git remote prune origin
```
```
# Undoing a merge
git pull $REMOTE $BRANCH
git reset --hard ORIG_HEAD
```
```
#  make a local branch into a remote branch
git push -u remote_name branch_name
```