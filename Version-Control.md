Version control is a system that registered changes and saves the last change. This makes it possible to access previous versions, so you for example can compare changes. So when something goes wrong, you can always look back to the last working state.

Local Version Control Systems = Simply save away in another directory. However, very error-prone and not suitable for team projects.

Centralized Version Control Systems = A single server that maintains all version files. Suitable for multiple developers, because everyone can individually upload or retrieve the files from the server. The disadvantages of this method are that the server must be on to access the files. If the database hard disk is corrupt, everything is lost.

Distributed Version Control Systems (DVCSs) = The users have stored the server's repository locally. This creates multiple "clones" of the server, which can recover when the server becomes corrupt. This is applied with Git.

# Git
Git stores its data in "snapshots", every time you "commit", or save the state of your project, Git takes a picture of what your files look like at the time. It then checks which files have not been changed and does not save them because it has already been saved from the previous version. Git sees its data more as "stream of snapshots".

The three states
Modified = means that the file has been changed but not committed yet.
Staged = means the file is marked to be committed in the current version.
Committed = means that the data is safely stored in the local database.

> Tip: Try to commit as often as possible in between work. Think of 5 to 6 small commits in between and a large commit at the end of the working day.

## Branch
A branch is a branch of your main project, this becomes a new environment. Here you can work out new ideas freely without affecting the main branch. The commits are also on the branch and when your elaboration is done it can be checked by others you work with and then added to the main branch.