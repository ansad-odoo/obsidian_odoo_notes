

# Branching:

```
git branch
```

## List branches:
- `-a` list both local and remote-tracking branches
- `-r` list remote branches
- `-m` rename branch and its reflog
- `-c` copy branch along with its config and reflog
- `-v` show commit hash/subject
- `--merged [<commit>]` List branches merged into `<commit>` default to HEAD
- `-d` Delete the branch

## Create branch and go to it: 
```
git switch -c <branch_name>
```

## Switch to other branch: 
```
git switch <branch_name>
```

## Watch commits:
```
git log --oneline --graph --all
```

- `--oneline` will make each commit in one line
- `--all` listing all of the branches
- `--graph` making the arrows to show the diverging

## Merge branches 

```
git merge <branch_1> -m "Merge branch_1 into main"

```
Git will create a merge commit combinging the two branches together into main

## Rebase branches:

```
Before:  A --- B --- C          (main)
                \
                 D --- E     (feat)

After `git switch feat && git rebase main`:
         A --- B --- C          (main)
                        \
                         D' --- E'   (feat)
                         
```
### Update `feat` so it sits on top of the latest `main`.
```
git switch feat && git rebase main
```

# GIT Reset

`git reset` reverses changes, by moving a branch reference backward in time to an older commit.
You can think of it as "rewriting hisotry" where `git reset` will move a branch backwards as if the commit had never been made.
Example:
```
git reset HEAD~1
```

`git reset` work for ocal branches on your own machine. 
Fr reverse changes and share those reversed changes with others. We use `git revert` 
```
git revert HEAD~
```

