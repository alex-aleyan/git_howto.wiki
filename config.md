### Short version:
```
# Config Levels:
# local - stored in .git/config per each repo. 
# global - user specific configuration stored in user's ~/.gitconfig
# system - applied to all users and all repos of the system and stored in /etc/gitconfig

git config --list
git config --global user.email "<YOU_GIT_ACCOUNT_EMAIL_HERE>"
git config --global user.name "<YOU_USERNAME_HERE>"

git config --global color.ui auto
git config --global color.branch auto
git config --global color.status auto

git config --global core.editor vim

git config --global  http.proxy http://<your proxy here>:80
git config --global https.proxy http://<your proxy here>:80
git config --global  http.postBuffer 1073741824 # 1G = 2^30 = 1073741824 
git config --global https.postBuffer 1073741824
git config --global  http.sslverify false
git config --global https.sslverify false
git -c http.sslVerify=false clone https://github.com/alex-aleyan/<REPO>.git
```

### Long version:
* Type this command to list config values:

    ```
    git config --list
    git config user.email "<YOU_GIT_ACCOUNT_EMAIL_HERE>"
    git config user.name "<YOU_USERNAME_HERE>"
    ```
* Initialize a git repo or clone an exisiting repo:

    ```
    git init hello_world
    git clone https://github.com/alex-aleyan/hello_world.git
    ```
  * If the above cloning fails, you might have to configure proxy:
    * Launch cmd and type:

        ```
        reg query "HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Internet Settings" | find /i "proxyserver"
        ```
    * In Git Bash Terminal, configure the proxy:

        ```
        git config --global  http.proxy http://<your proxy here>:80
        git config --global https.proxy http://<your proxy here>:80
        ```
### Prevent GIT from saving your credentials
[source](https://stackoverflow.com/questions/37182847/how-do-i-disable-git-credential-manager-for-windows) \
Either:
   - avoid checking the **Git Credential Manager** checkbox during the Git for Windows installer, 
   - (if after installation) run the Bash shell as Administrator and use ```git config --edit --system``` (**C:\Program Files\Git\etc\gitconfig**) to remove the ```helper = manager``` line so that it is no longer registered as a credential helper.

For bonus points, use ```git config --edit --global``` and insert:
```
[core]
    askpass =
```