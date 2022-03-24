### Content:
- [common commands](https://github.com/alex-aleyan/git_howto/wiki/GIT-tips#commonly-used-commands)
- [git cherry-pick](https://github.com/alex-aleyan/git_howto/wiki/GIT-tips#cherry-pick-command)

### Overview:
#### Cloning:
    ```
    git clone <link>
    cd <git repo>
    git checkout <branch name>
    ```
#### Commonly used commands:
- Info:
    - show state of your clone:
        ```
        git status
        ```
    - show git history:
        ```
        git log
        git log --graph --decorate --pretty=oneline --abbrev-commit
        ```
    - Show commit history by author name:
        ```
        git log --pretty=format:"%cn %h %ci" --name-only --no-merges --author=<name>
        ```
    - Listing of changed files:
        ```
        git diff --name-only <SHA, tag start> <SHA, tag end>
        ```
    - To add output from above to a tarfile:
        ```
        cat <list of files with full paths> | xargs tar cvpf <tarfile>
        ```
- Branching:
    -  Show available branches
        ```
        git branch
        git branch -a
        ```
    -  Fetch remote branch updates
        ```
        git fetch
        git fetch origin <branch name>
        ```
    -  Pull and merge updates from server into current branch
        ```
        git pull
        git pull origin <branch name>
        ```
- stage the files:
    ```
    git add <file name>
    git add .
    ```
- discard changes in working directory (before committed)
    ```
    git checkout -- file 
    ```
- committing changes 
    ```
    git commit -m "<YOU MESSAGE HERE>"
    ```
- Push commit to the server
    ```
    git push origin <branch name>
    git push
    ```
### Cherry-pick command:
- 
    ```
    git log --oneline
    git log --oneline <branch name>
    git log --oneline master
    git cherry-pick <hash>
    ```
- cherry pick a particular branch
    ```
    git checkout feature
    it log --oneline feature
    git cherry-pick <hash>
    ```
- To cherry pick a range of commits via hash
    ```
    git checkout <branch>
    git log --oneline feature
    git cherry-pick <older commit hash>^..<newer commit hash>
    ```
- Use **-x** option to inherit the original commit reference:
    ```
    git cherry-pick -x <hash>
    ```
- Use **-e** option to change the commit message when cherry-picking
    ```
    git cherry-pick -e <hash>
    ```
- If conflicts occure, use status command to read the message
    ```
    git status
    ```
### Comparing Branches:
- 
    ```
    git diff <branch1>..<branch2>
    git diff master..feature
    ```
- Using three dots compares the top of the right branch (the HEAD) with the common ancestor of the two branches:
    ```
    git diff feature1..feature2
    ```
- Compare commits between two branches
    ```
    git log feature1..feature2
    git log --oneline --graph --decorate --abbrev-commit feature1..feature2
    ```
- Compare specific file between two branches
    ```
    git diff feature1..feature2-- <file>
    git diff feature1...feature2-- <file>
    ```
- Sourcetree Git GUI
    ```
    
    ```
### Resetting to HEAD:
### Stash:
### Removing Files:
### Hard/Soft/Mixed Resets:
### Rebasing:
### Unstaged files: