1. generate key:```ssh-keygen -t ed25519 -C "your_email@example.com"```
1. Add your SSH private key to the ssh-agent ```ssh-add ~/.ssh/id_ed25519```
1. Launch ssh agent: ``` eval `ssh-agent -s` ```
1. Copy content of generated github.pub to github account: 
    1. go to **https://github.com/settings/keys**.
    1. click **New SSH Key**.
    1. paste the content of **~/.ssh/id_ed25519.pub** into the web window.
1. Test ssh passwordless login:```ssh -T git@github.com```
1. Clone the repo over ssh:```git clone ssh://git@github.com/alex-aleyan/xilinx.git```
1. To switch the local repo from https to ssh to pull and push updates:
    1. Display configured url:
        ```
        git remote -v
            origin	https://github.com/alex-aleyan/<REPO_NAME_HERE>.git (fetch)
            origin	https://github.com/alex-aleyan/<REPO_NAME_HERE>.git (push)
        ```
    1. switch from http to ssh: ```git remote set-url origin git@github.com:alex-aleyan/xilinx.git```
    1. check if the url was updated:```git remote -v ```