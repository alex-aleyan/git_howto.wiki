A Git submodule allows you to keep one Git repository as a subdirectory inside another Git repository. This is ideal for managing shared libraries, microservice dependencies, or core engines while keeping their commit histories completely separate.[w3schools](https://www.w3schools.com/git/git_submodules.asp). 

1. Adding a New Submodule. To embed an external repository into your project, run the ```git submodule add``` command from your main repository's root folder:
    ```
    bash
    git submodule add https://github.com path/to/folder
    ```
    - What happens: This creates a new directory, clones the subproject into it, and generates a hidden .gitmodules file in your root directory.
    - Commit the changes: Git tracks this submodule as a specific commit pointer, not as a folder of files. You must commit this pointer change:
    ```
    bash
    git add .gitmodules path/to/folder
    git commit -m "Add external library as submodule"
    ```
1. Cloning a Project That Already Has Submodules. If you use a standard ```git clone``` on a project with submodules, the submodule directories will appear completely empty. You have two options to download the code ([youtube](https://www.youtube.com/watch?v=vix3qbmGAfs&t=5):
    - Option A: Clone Everything at Once (Recommended)Use the --recurse-submodules flag during cloning to pull the main repo and all sub-repositories automatically:
    ```
    bash
    git clone --recurse-submodules https://github.com
    ```
    - Option B: Fix Empty Folders After CloningIf you already cloned the project using the standard command, initialize and fetch the content manually [youtube](https://www.youtube.com/watch?v=De8Bc1VxcGQ&t=393):
    ```
    bash
    git submodule update --init --recursive
    ```
1. Updating Submodules. Submodules do not automatically update when the external repository gets new commits. You must pull updates explicitly.
    - Fetch Latest Remote Changes. To pull the newest updates from the submodule's online repository and update your local files:
    ```
    bash
    git submodule update --remote --merge
    ```
    - Update the Main Repository Pointer. Once your local submodule updates, you must commit the new pointer so your team stays in sync[youtube](https://www.youtube.com/watch?v=vix3qbmGAfs&t=5):
    ```
    bash
    git add path/to/folder
    git commit -m "Update submodule to latest version"
    git push
    ```
1. Working Inside a Submodule. Because a submodule is a fully independent Git repository, you can navigate inside it to write code, switch branches, or view history.
    - Check status: See the exact commit your submodule is currently pointing to:
    ```
    bash
    git submodule status
    ```
    - Make changes: Move into the folder and treat it like a normal repository:
    ```
    bash
    cd path/to/folder
    git checkout main
    # Edit files, commit, and push your changes directly to the submodule's remote repo
    git commit -am "Fix bug in library"
    git push origin main
    ```
1. Removing a Submodule. Deleting a submodule requires unregistering it from Git's configuration files and deleting the folder. Run these commands from the main project root:
    ```
    bash
    # De-initialize the submodule from internal Git tracking
    git submodule deinit -f path/to/folder
    
    # Delete the submodule directory from the working tree and Git index
    git rm -f path/to/folder
    
    # Manually remove the internal Git history directory for the submodule
    rm -rf .git/modules/path/to/folder
    ```
    - Finish by opening your ```.gitmodules``` file, deleting any leftover lines referencing that repository, and committing the deletion