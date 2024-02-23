## How to push pull from a repo you do not own:
***

* FORK THE REPO
* NAVIGATE TO THE FOLDER TO CLONE THE REPO `cd Desktop/Stutter_DSI_Project`
* CLONE THE FORKED REPO `git clone https://github.com/erdemiraysu/ml-stuttering-events-dataset.git`
* NATIVATE TO THE LOCAL REPO FOLDER `cd ml-stuttering-events-dataset`
* CREATE A NEW BRANCH WITH A DISTINCT NAME `git checkout -b use-np-genfromtxt`
* MAKE SURE YOU ARE ON THE BRANCH (use-np-genfromtxt) `git branch` 
* OPEN THE SCRIPT YOU WANT TO EDIT IN VS VODE `code download_audio.py` 
* UPDATE THE CODE ON VS CODE AND SAVE
* STAGE THE CHANGE(S) `git add .`
* COMMIT THE CHANGES WITH A DESCRIPTIVE TEXT `git commit -m "replace np.loadtxt() with np.genfromtxt()"`    
* PUSH THE BRANCH BACK TO THE FORKED REMOTE REPO `git push origin use-np-genfromtxt`
* OPEN THE FORKED REPO ON GITHUB
* MAKE SURE THE MAIN REPO YOU WANT TO PULL TO AND YOUR OWN BRANCH ARE COMPARED WITH NO CONFLICTS
* OPEN PULL REQUEST ON GITHUB!

## How to push pull from a repo you are already part of:
* CLONE THE REPO ONCE AND THEN BEFORE CREATING A NEW BRANCH ONLY PULL
* NAVIGATE TO THE FOLDER TO THE CLONED REPO
* FETCH THE REPO: `git fetch` (download the latest changes from the remote repository into your local repository.)

`git fetch` downloads the changes to your local repository, but it does not modify your working files or merge the changes with your local branch. You can review the changes and decide if you want to merge them manually using `git merge`. 

`git pull` automatically merges the changes with your local branch.

`git fetch` is useful for downloading the latest changes without automatically merging them with your local branch, while `git pull` is useful for downloading and merging the changes automatically. It is generally recommended to use `git fetch` if you want to review the changes before merging them and use `git pull` if you are sure you want to merge the changes immediately.

* CREATE A NEW LOCAL BRANCH: `git checkout -b PyannoteTxt-PraatTextGrid-integration`
* MAKE THE CHANGES TO THE FILES:
* STAGE THE CHANGES IN YOUR WORKING DIRECTORY `git add .`
* COMMIT THE CHANGES: `git commit -m "commit message"`
* PUSH THE NEW BRANCH TO REMOTE REPO: `git push -u origin PyannoteTxt-PraatTextGrid-integration`
* If you want others to see the new branch, you can notify them to run `git fetch` to download the new branch to their local repository.

(Git stash) if you have made changes to ignore otherwise commit them first. 
`git stash` is a command in Git that allows you to temporarily save your changes and revert your working directory to a clean state. This can be useful if you are working on a branch and need to switch to another branch without committing your changes, or if you have made changes that you are not ready to commit yet but need to work on something else.
`git stash save "stash message"`