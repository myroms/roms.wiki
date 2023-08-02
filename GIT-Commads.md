# Useful Unix GIT Commands

| Command   |  Description |
| --------- | ------------ |
| **git add** [_FileName_] | Add a file to the repository staging area |
| **git branch** | List all local branches (the asterisk denotes the current branch) |
| **git branch -a** | List all local and remote branches |
| **git branch -d** [_BranchName_] | Delete a local branch |
| **git branch -D** [_BranchName_] | Delete a local branch forcefully |
| **git checkout -b** [_BranchName_] | Create a new local branch and switch to it |
| **git checkout** [_BranchName_] | Switch to an existing local or remote branch |
| **git difftool -d** [_BranchName1_ _BranchName2_] | Compare the difference between two branches with **`KDIFF3`** |
| **git log** | View repository changes |
| **git log --summary** | View repository detailed changes |
| **git pull** | Update local repository or branch to the newest origin commit |
| **git push origin --delete** [_BranchName_] | Delete a remote branch |
| **git push -u origin** [_BranchName_] | Push changes to the remote repository (and remember the branch) |
| **git status** | check/display changes to the repository or particular branch |