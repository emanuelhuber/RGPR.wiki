Adapted from [atlassian](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow)

1. A developer 'forks' an 'official' server-side repository. This creates their own server-side copy
2. Clone the new server-side copy to your local system
    ```
    git clone https://github.com/username/RGPR.git
    ```
3. Add Git remote path for the 'official' repository to the local clone
    convention:
    - `origin` = name of the remote for your forked repository (automatically created when you run git clone)
    - `upstream` = name of the remote  for the official repository.

    create the upstream remote:
    ```
    git remote add upstream https://github.com/emanuelhuber/RGPR.git
    ```
4. Create a new local feature branch and switch to it
    ```
    git checkout -b feature_branch_name
    ```
    Notes:
    - `-b` argument is to switch directly to the created branch
    - to find out what branches are available and what the current branch name is, execute `git branch`
5. Make changes on the new branch (edit code) and commit these changes:
    ```
    git commit -a -m "comment to my commit"
    ```
6. Push the branch to the developer's own server-side copy
    ```
    git push origin master
    ```
7. The developer opens a pull request from the new branch to the 'official' repository.
8. The pull request gets approved for merge and is merged into the original server-side repository