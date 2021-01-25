1. generate key:```ssh-keygen -t rsa -f github```
1. Copy content of generated github.pub to github account: 
    1. go to **https://github.com/settings/keys**.
    1. click **New SSH Key**.
    1. paste the content of **~/.ssh/github.pub** into the web window.
1. Test ssh passwordless login:```ssh -T git@github.com```
1. Clone the repo over ssh:```git clone ssh://git@github.com/alex-aleyan/xilinx.git```
1. To switch the local repo from https to ssh to pull and push updates:
    
    ```
    git remote -v
        origin	https://github.com/alex-aleyan/<REPO_NAME_HERE>.git (fetch)
        origin	https://github.com/alex-aleyan/<REPO_NAME_HERE>.git (push)
    switch from http to ssh: git remote set-url origin git@github.com:alex-aleyan/xilinx.git
    git remote -v
    ```