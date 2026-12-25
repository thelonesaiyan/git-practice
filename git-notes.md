# Git Notes

## Level 1: Basics

### git status
    This command helps us to check the working tree, Basically it will give you the information about the changes which are done in the code.

    To use it before the commits or pushing the changes to remote branches
    
    Example:

    ```bash
    git status
    ```
    
    On branch main

    No commits yet

    Untracked files:
    (use "git add <file>..." to include in what will be committed)
        git-notes.md
    

### git add
    This command helps us to move the local changes to a staging area, from where we can mve these changes to remote servers.

    To use it after doing the changes and select the changes which we want to add to the remote server via the commits.
    Example: 

    ```bash
    git add '<file-name>' or git add .
    ```

    Note: if we use '.' it will select all the files in local which are changed, newlycreated, untracked after the last commit

### git commit
    This command helps us to add a description to inform what changes does this commit containg the files has.

    To use it for adding the info about the commit.

    ```bash
    git commit -m "Git Commands Basics notes"
    ```

