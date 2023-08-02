| Command   |  Description |
| --------- | ------------ |
| **git add** <_FileName_> | Add a file to the repository staging area |
| **git branch** | List all local branches (the asterisk denotes the current branch) |
| **git branch -a** | List all local and remote branches |
| **git branch -d** <_BranchName_> | Delete a local branch |
| **git branch -D** <_BranchName_> | Delete a local branch forcefully |
| **git branch -m** <_OldName_> <_NewName_> | Rename a local branch |
| **git checkout -b** <_BranchName_> | Create a new local branch and switch to it |
| **git checkout** <_BranchName_> | Switch to an existing local or remote branch |
| **git clone** _RepositoryURL_ | Clone a public repository |
| **git commit -am** "<_Message_>" | Commit changes to all files |
| **git commit -am** "<_Message_>" **-m** "<_MessageURL_>" | Commit changes to all files with two message lines |
| **git commit --amend -m** "<_NewMessage_>" | Amend previous commit message |
| **git diff** | Show all changes between HEAD and working branch |
| **git diff** <_FileName_> | Show changes for a specific file between HEAD and working branch |
| **git difftool -d** <_BranchName1_> <_BranchName2_> | Compare the difference between two branches with **`KDIFF3`** |
| **git fetch** | Retrieve new work done by other people |
| **git log** | View repository changes |
| **git log --oneline** | Show the list of commits in one-line format |
| **git log --summary** | View repository detailed changes |
| **git merge --no-ff --no-commit** <_BranchName_> | Merge a branch into the active branch |
| **git pull** | Update local repository or branch to the newest origin commit |
| **git push origin --delete** <_BranchName_> | Delete a remote branch |
| **git push -u origin** <_BranchName_> | Push changes to the remote repository (and remember the branch) |
| **git reset --hard HEAD~1** | Undo last commit |
| **git revert** <_CommitID_> | Revert commit changes |
| **git status** | Check/display changes to the repository or particular branch |
| **git tag** | List all tags |