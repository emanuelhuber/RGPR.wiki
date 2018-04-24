Adapted from [atlassian](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow)

# Initialisation
1. Fork an 'official' server-side repository. This creates your own server-side copy
2. Clone the new server-side copy to your local system
    ```
    git clone https://github.com/username/RGPR.git
    ```
    and move to the created "RGPR" repository
    ```
    cd RGPR
    ```
3. Add Git remote path for the 'official' repository to the local clone
    convention:
    - `origin` = name of the remote for your forked repository (automatically created when you run git clone)
    - `upstream` = name of the remote  for the official repository.

    create the upstream remote:
    ```
    git remote add upstream https://github.com/emanuelhuber/RGPR.git
    ```
4. Check if the connection with the github works
    ```
    git remote -v
    ```

# Create a new branch
1. Before you create a new branch, make sure that:
    - you are in the master branch (i.e., the checked out branch is master)
        ```
        git checkout master
        ```
    - the master branch on your local machine is up-to-date with the official master branch
        ```
        git pull upstream master
        ```
2. Create a new local feature branch and switch to it
    ```
    git checkout -b feature_branch_name
    ```
    Notes: `-b` argument is to switch directly to the created branch
3. Push the branch on github :
    ```sh
    git push origin feature_branch_name
    ```
    Notes:
    - execute `git branch` to find
5. Make changes on the new branch (edit code) and commit these changes:
    ```
    git commit -a -m "comment to my commit"
    ```
6. Open a pull request from the new branch `feature_branch_name` to the 'official' repository
    1. check that your branch is up-to-date with the official branch
        ```
        git pull upstream master
        ```
    2. Push the branch to the developer's own server-side copy
        ```
        git push origin feature-branch
        ```
    3. Open a pull request from the new branch `feature_branch_name` to the 'official' repository
7. The pull request gets approved for merge and is merged into the original server-side repository