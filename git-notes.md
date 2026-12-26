# Git Notes

## Level 1: Basics

### git init
- This command is used to make a project/directory to be tracked by git, It creates a hidden folde `.git` which will store the history of that project/directory.
- This will be executed or runned only in the start of the projects.
- Example: 
    ```
    git init
    ```

### git diff
- This will tell the differences line by line for each files, `+` means added and `-` means removed
- Whenever we want to see the differences done we can use this command
- Example:
  `it gives the difference between the working folder vs staging area` 
  ``` 
  git diff
  ```
  `it gives the difference between staging area vs last commit`
  ```
  git diff --staged
  ```

### git log 
- This tells the information about the commits (newest first)
- Example : 
  ```
  git log
  git log --oneline
  git log -p
  ```

### git status
- This command helps us to check the working tree, Basically it will give you the information about the changes which are done in the code.

- To use it before the commits or pushing the changes to remote branches
    
- Example:
    ```
    git status
    ```
    result : 
    ```
    On branch main
    No commits yet
    Untracked files:
        (use "git add <file>..." to include in what will be committed)
            git-notes.md
    ```
    

### git add
- This command helps us to move the local changes to a staging area .

- To use it after doing the changes and select the changes which we want to add to the remote server via the commits.
- Example: 
    ```
    git add '<file-name>'
    git add .
    ```
``Note: if we use '.' it will select all the files in local which are changed, newlycreated, untracked after the last commit``

### git commit
- This command helps us to add a description to inform what changes does this commit containg the files has.

- To use it for adding the info about the commit.
- Example: 
   ```
   git commit -m "Git Commands Basics notes"
   ```
   `update the last commit message`
   ```
   git commit --amend -m "new message" 
   ```

### git fetch
- This helps in updating the local branches with the new changes happened at the remote basically it fetch the remote commits done after the last local commit,
- This does not update the local branch tree, so safe to use
- Example :
  ```
  git fetch
  ```

### git pull
- This is the fetch command only but with the extra fetaure which is it will update our local branch history with the remote one.
- Example : 
  ```
  git pull
  ```

### git push
- This helps in moving the commits(changes) from the local machine to the remote server.
- Example : 
  ```
  git push
  ```

### git switch
- It helps to move between different brnaches in our git trees.
- It also helps in creating a branch 
- Example : 
  ```
  git switch -c <branch-name>
  ```

### git branch
- This command gives the list of all the branches and `*` this before the branch name identifes your current branch
- This also helps in maintaing the branchs in git like create, delete, update
- Example : 
  ```
  git branch
  ```
  `to delete a branch we can use`
  ```
  git branch -d <branch-name>
  ```

### git merge 
- This helps to merge two branches, basically move one branch changes which are not present in another branch to that branch.
- It add changes of the branch mentioned after merge in comamnd to the current branch
- Example: 
  ```
  git merge <branch-name>
  ```
  `experimenet for conflict`
  `to abort the merge conflict use this command`
  ```
  git merge --abort
  ```

### git restore
- This helps in reverting the changes in local unstaged files permanently
- Example: 
  ```
  git restore <file-name>
  ```
  `to revert staged changes but keep them in local`
  ```
  git restore --staged <file-name>
  ```

### git reset
- This helps in reverting the commited changes to the staging area
- Example : 
  ```
  git reset --soft HEAD~1
  ```

### git revert
- This helps in reverting a pushed commit to remote, by adding a additional commit which tells that the revert for that commit is done
- Example: 
  ```
  git revert <commit-id>
  ```

### git stash
- This command helps in saving the uncommitted changes or the changes which are not moved to staging area, and will not be required to move these changes now but later.
- Example: 
  ```
  git stash
  ```
  `to list the stashed changes use`
  ```
  git stash list
  ```
  `to get the changes back use this`
  ```
  git stash pop
  ```
  `to move the untracked files as well use`
  ```
  git stash -u
  ```

### git tag
- This helps in creating a label or identifier for a commit. Used for versioning. It makes kind of a seperate branch which can not be modified later
- Example:
  ```
  git tag <tag-name>
  ```
  `If wanted to create a tag from a specifc commit use`
  ```
  git tag <tag-name> <commit-id>
  ```
  `If you want to create a tag with more details like date, message`
  ```
  git tag -a <tag-name> <commit-id> -m "Message"
  ```
  `to list all tags`
  ```
  git tag
  ```
  `to delete a tag from local or remote`
  ```
  git tag -d <tag-name>
  git push origin --delete <tag-name>
  ``` 

### git rebase
- This helps in merging two branch changes sequencially, like it maintains the commit history of both the branches, and instead of adding everything in a single commit,
  it hepls in mainting the history clean and more informative.
- Example:
  `<target-branch> is the brnach whos changes you want on your current brnach`
  ```
  git rebase <target-branch>
  ```

### git cherrypick
- This helps in taking specific commits from a different brnach in the current branch
- Example:
  ```
  git cherr-ypick <commit-id>
  ```

### git reflog
- This is the history log book of the HEADs, it maintains all the info of the HEAD in local memory and it expires after sometime.
- Example:
  ```
  git reflog
  ```
  `to rescue a change/commit use this method for cleaner approach`
  ```
  git branch <branch-name> <recover-commit-id>
  git merge <branch-name>
  ```
