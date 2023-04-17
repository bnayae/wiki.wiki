# Branches

- Delete branches which don't have remote

```js
// show which branch should be deleted from local 
git fetch -p

// delete the branches using
git branch -d branch_a branch_b
```

# [GitHub CLI](https://github.com/cli/cli#installation)

- Install  
  WIN: `winget install --id GitHub.cli`

# Fork

- [Sync upstream fork](https://www.clarkrichards.org/2021/11/28/forking-and-syncing-branches-with-git-and-github/)

# Revert

- Revert back 3 commits:
  - `git revert --no-commit HEAD~3..HEAD`
  - `git revert --no-commit HEAD~2^..HEAD`  
    - ^ = its parent

- Revert up to a commit not incudes the commit itself
  - `git revert --no-commit 0766c053..HEAD`

- Another way to run revert is to specify commits one by one from newest to oldest:
  - `git revert --no-commit HEAD HEAD~1 HEAD~2`
  - `git revert --no-commit 676ec 735c5`

- [How to undo a faulty merge with revert command in Git?](https://www.tutorialspoint.com/how-to-undo-a-faulty-merge-with-revert-command-in-git)

*The --no-commit option tells git to do the revert, but do not commit it automatically.*

## Resources
- [how to revert multiple recent commits](http://serebrov.github.io/html/2014-01-04-git-revert-multiple-recent-comments.html)

# Git Visualization

- [Gource](https://gource.io/#introduction)
![image.png](/.attachments/image-981f447b-0a0a-4e81-beee-a93d007b89f0.png)
```bash
gource.cmd -f -s 2 -c 4 .
gource.cmd -f -c 4 .
```

# Stash

[See more](https://gist.github.com/hofmannsven/6814451#stash)

## Put in stash: 

```
git stash save "Message"
```

## Show stash: 
```
git stash list
```

## Show stash stats: 
```
git stash show stash@{0}
```

## Create branch from stash:
```
git stash branch new_branch
```

## Delete custom stash item: 
```
git stash drop stash@{0}
```