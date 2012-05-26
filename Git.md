```
# delete a local branch
git branch -d email
```

```
# Delete a branch from remote repo
git push origin :email
```

```
# remove branches from local which were deleted in remote
git remote prune origin
```

```
# Undoing a merge
git pull $REMOTE $BRANCH #merge
git reset --hard ORIG_HEAD #undo
```

```
#  make a local branch into a remote branch
git push -u origin branch_name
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

```
# View all unpushed commits
git log origin/master..HEAD
```

```
#Find out which branch contains a change
git branch --contains 50f3754
```

```
#Find out if a change is part of a release
git name-rev --name-only 50f3754
# result tags/v2.3.8~6 the commit is 6 commits before v2.3.8 tag

# Can also feed in from command line and can detect SHAs inside text
echo text | git name-rev --stdin
```

```
#Show branches, tags in git log
git log --oneline --decorate
```

```
#Diff by highlighting inline word changes
git diff --word-diff
```

```
# Pushing

# push local mybranch into the master branch of staging remote
git push staging-remote mybranch:master

# if it needs to be automated set this config
git config remote.[remoteName].push [localBranchName]:[remoteBranchName]
```