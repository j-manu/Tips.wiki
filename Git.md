```
# delete a local branch
git branch -d email
```

```
# Delete a branch from remote repo
git remote prune :email
```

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

```
# Reset to a desired commit

# reset the index to the desired tree
git reset 56e05fced

# move the branch pointer back to the previous HEAD
git reset --soft HEAD@{1}

git commit -m "Revert to 56e05fced"

# Update working copy to reflect the new commit
git reset --hard
```

***Searching History***

```
# search when the string changed in all history
git log -S'checkURL'

# search when the string changed in all history in a particular file
git log -S'checkURL' -- app/models/user.rb

# search git commit messages
git log --grep='directory'
```

```
#tracking branches
git checkout origin/frotz           -> detaches HEAD

git checkout -b frotz origin/frotz  -> tracking

git checkout -t origin/frotz        -> tracking

git checkout frotz                  -> tracking

git checkout -t frotz     -> fatal: Missing branch name
```