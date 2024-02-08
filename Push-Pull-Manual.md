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
