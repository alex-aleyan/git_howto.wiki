### Cheat Sheets:

[[GIT Cheat Sheet|https://github.github.com/training-kit/downloads/github-git-cheat-sheet.pdf]] \
[[GIT CLI in detail|http://cheat.errtheblog.com/s/git]]

### Tutorials:
[[GIT javatpoint|https://www.javatpoint.com/git]]\
[[GIT Handbook|https://guides.github.com/introduction/git-handbook/]] \
[[GIT Visual Reference|http://marklodato.github.io/visual-git-guide/index-en.html]] \
[[Resources to Learn GIT|http://try.github.io/]] \
[[GIT Tutorials for all Levels|https://gist.github.com/jaseemabid/1321592]]

### Cheatsheet:

**Expand Pages on the right ->** \
https://education.github.com/git-cheat-sheet-education.pdf

**Quick Reference:**

Clone all ([Reference](https://stackoverflow.com/questions/19576742/how-to-clone-all-repos-at-once-from-github/32833411#32833411)):
[Private Token Reference](https://stackoverflow.com/questions/19576742/how-to-clone-all-repos-at-once-from-github/32833411#32833411)
```
#!/bin/bash


user_name="alex-aleyan"

all_repos=( $(curl "https://api.github.com/users/alex-aleyan/repos?page=1&per_page=100" | grep -e 'git_url*' |  cut -d \" -f 4 ) )

for a_repo in ${all_repos[@]}
do 
    echo "git clone $a_repo";
    git clone $a_repo
done
```

#### Getting repo information:
```git status``` \
```git log``` \
```git log --stat``` \
```git log --pretty=oneline``` \
```git log --pretty=oneline --abbrev-commit``` \
```git diff-tree --no-commit-id --name-only -r b7ec990``` \
```git diff-tree --no-commit-id --name-only -r HEAD```

```git clone https://github.com/alex-aleyan/<REPO_NAME_HERE>.git```

#### Tagging: \
https://git-scm.com/book/en/v2/Git-Basics-Tagging

#### Tracking/Untracking files: \
```git ls-files ``` \
```git add -A ``` \
```git rm --cached <filename|wildcard>``` \
```git rm -r --cached <filename|wildcard>``` \
```git clean -n``` Test which missing files will be cleaned from being tracked\
```git clean -f``` actually clean the missing file from being tracked \
```git clean -fd``` remove untracked files BE CAREFUL WITH THIS!

#### To compare versions:
  * Compare CURRENT vs STAGED (added but uncommited): \
    ```git diff <filename>```
  * Compare CURRENT CONTENT OF FILE (STAGED/UNSTAGED) vs LAST COMMIT, 1 COMMIT BEFORE LAST COMMIT, 2 COMMITS BEFORE LAST COMMIT: \
    ```git diff HEAD <filename>``` <- Last Commit \
    ```git diff HEAD~ <filename>``` or ```git diff HEAD~1 <filename>``` <- 1 before last commit \
    ```git diff HEAD~2 <filename>``` <- 2 before last commit
  * Compare STAGED vs LAST COMMIT: \
    ```git diff --cached <filename>``` \
    ```git diff --staged <filename>```


```vimdiff fileXchange.lua <( git show master~1:./fileXchange.lua )``` \
```git show master~1:./fileXchange.lua``` \
```git difftool master master~2 -- fileXchange.lua``` \
```git diff``` unstaged changes (not yet staged by ```git add <file>```) \
```git diff --staged``` staged changes (staged by ```git add <file>```) \
```git diff --cached``` same as ```--staged``` ? \
```git diff HEAD``` staged  and unstaged changes \
```git diff --stat``` gives summary \
```git diff --check``` checks for conflics and white space corrections \

```git log -- <file>``` \
```git show <HASH>:<file>```

#### To undo commit: \
https://stackoverflow.com/questions/15772134/can-i-delete-a-git-commit-but-keep-the-changes \
```git commit -m 'initial commit'``` \
```git reset --soft HEAD~1 #preserves changes``` \
```git reset --hard HEAD~1 #discards changes``` \
```git branch``` \
```git checkout master``` \
```git checkout <test commit hash>``` https://code.likeagirl.io/how-to-undo-the-last-commit-393e7db2840b \
```git revert <unwanted commit hash>``` https://code.likeagirl.io/how-to-undo-the-last-commit-393e7db2840b\

```git push --set-upstream https://github.com/alex-aleyan/<REPO_NAME_HERE>.git``` \
```git pull https://github.com/alex-aleyan/REPO_NAME_HERE>.git```

#### To remove last N number of commits and push the updates upstream to the github: \
```git reset –hard HEAD~``` \
```git reset –hard HEAD~3``` \
```git push <link to the github repo> +master```

#### Git hub LFS: \
```git lfs install``` \
```git lfs track "*.pdf"``` \
```cat '*.pdf filter=lfs diff=lfs merge=lfs -text' >> .gitattributes``` \
```git add .gitattributes``` \
```git lfs ls-files```

#### **Peer's certificate issue work around:**
1. Useful links:
    1. [setting up proxy](https://gist.github.com/evantoli/f8c23a37eb3558ab8765)
    1. [403 error (use \<username\>github.com/\<username\>/\<reponame\>.git)](https://www.a2hosting.com/kb/developer-corner/version-control-systems1/403-forbidden-error-message-when-you-try-to-push-to-a-github-repository)
1. Useful git configuration commands:

    ```
    git config --global  http.proxy http://<your proxy here>:80
    git config --global https.proxy http://<your proxy here>:80
    git config --global http.postBuffer 1073741824
    git config --global https.postBuffer 1073741824
    git config --global http.sslverify false
    git config --global https.sslverify false
    git -c http.sslVerify=false clone https://github.com/alex-aleyan/<REPO>.git
    ```
1. Global ~/.gitconfig file:
    1. First, make sure that Meld is in the path; add ```setx path "c:\Program Files (x86)\Meld;%PATH%"``` to your windows startup file C:\Users\Alex Aleyan\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup\winrc.bat
    1. Add this configurations to your ~/.gitconfig
    
    ```
    [diff]
        tool = meld
    [difftool]
        prompt = false
    [difftool "meld"]
        cmd = meld "$LOCAL" "$REMOTE"
    ```