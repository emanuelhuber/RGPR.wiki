Adapted from [atlassian](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow)

1. A developer 'forks' an 'official' server-side repository. This creates their own server-side copy.
2. The new server-side copy is cloned to their local system.
    ```
    git clone https://github.com/username/RGPR.git
    ```
3. A Git remote path for the 'official' repository is added to the local clone.
    convention:
    - `origin` = name of the remote for your forked repository (automatically created when you run git clone)
    - `upstream` = name of the remote  for the official repository.

    create the upstream remote:
    ```
    git remote add upstream https://github.com/emanuelhuber/RGPR.git
    ```
4. A new local feature branch is created.
5. The developer makes changes on the new branch.
    In the developer's local copy of the forked repository they can edit code, commit changes, and create branches just like in other Git workflows:
    ```
    git checkout -b some-feature
    # Edit some code
    git commit -a -m "Add first draft of some feature"
    ```

6. New commits are created for the changes.
7. The branch gets pushed to the developer's own server-side copy.
8. The developer opens a pull request from the new branch to the 'official' repository.
9. The pull request gets approved for merge and is merged into the original server-side repository