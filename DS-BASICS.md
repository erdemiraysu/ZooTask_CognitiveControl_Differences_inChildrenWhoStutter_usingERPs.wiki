## Colab Basics:
* Google Colab, short for Google Colaboratory, is a free cloud-based platform that provides an interactive environment for writing and executing Python code. It allows users to run Python notebooks directly in their web browser without needing to install any software locally. Colab offers integration with Google Drive and provides access to GPU and TPU resources for accelerating computation. 

## Jupyter notebook Basics:
Jupyter Notebooks are interactive computing environments that allow users to create and share documents containing live code, equations, visualizations, and narrative text. They support various programming languages, with Python being the most popular.
* Code Cells: Users can write and execute code in cells, which can be individually run to see the output. 
* Markdown Cells: Text can be formatted using Markdown syntax, add explanations, documentation, and visualizations alongside their code.
* Rich Outputs: Notebooks can display rich media outputs, including tables, plots, images, and interactive widgets, enhancing the communication of ideas and results.
* Support for Various Kernels: Jupyter Notebooks support multiple programming languages through different kernels, enabling users to work with languages such as Python, R, Julia, and more in the same notebook.
* Collaboration: Notebooks can be easily shared and collaborated on through platforms like JupyterHub, GitHub, and Google Colab, fostering teamwork and knowledge sharing.

# OPEN NOTEBOOK
* Open from Prep onto Colab
* Connecting to a **hosted runtime** in Google Colab means establishing a connection between your Colab notebook and a remote virtual machine (VM) that is already set up with the necessary software and libraries for running your code.
* `!pip freeze`
* `!pip install`
* Save to Drive or Download.
* Can upload data files - need to.
* If you have it locally saved and have anaconda installed open it locally on the webbrowser using terminal.


* GO OVER Introduction to Variables opened directly from FLATIRON: Numeric Types and Booleans TEACH HOW TO USE AI?
* GO OVER Your First Jupyter Notebook by uploading. 
* `!pip freeze`







## ANACONDA:
* Anaconda is a popular open-source distribution of the Python and R programming languages.
* It also comes with its own package manager called Conda: **a powerful package manager** that simplifies the installation and management of packages and dependencies.

## VIRTUAL ENVIRONMENTS: 
* Anaconda allows users to create and manage isolated environments, called conda environments, which contain different sets of packages and dependencies for different projects.
* Virtual environments allow you to install project-specific dependencies without affecting the system-wide Python installation without affecting the system-wide Python installation.
* Isolation: Virtual environments create isolated environments for each project, preventing conflicts between package versions and system-wide dependencies.
* DO NOT clutter the global Python environment with unnecessary packages.
* Reproducibility: By encapsulating project dependencies, virtual environments ensure that others can replicate your development environment, making collaboration easier and reducing compatibility issues.

## HAVE the perseverance to finish the job
My advise - understand all of it so you can set things up again
TAKE NOTES FOR STEPS YOU HAVE TAKEN. 

## CONDA
* `cd /` root
* `pwd` show me the current directory
* NAVIGATE TO THE FOLDER YOU WANT THE ENV IN: IDEALLY NOT INSIDE THE REPO FOLDER
`cd /Users/aysuerdemir/Desktop/Stutter_DSI_Project`
* CHECK PYTHON VERSION: `python --version` 
* CREATE THE NEW ENVIRONMENT WITH NEWEST PYTHON: `conda create -n newenv python=3.11`
* ACTIVATE THE ENV: `conda activate newenv` MAKE SURE NEW ENV SHOWS UP IN THE COMMAND LINE
* CHECK PYTHON VERSION: `python --version` 
* CHECK LIST OF ALL PACKAGES: `conda list` 
* INSTALL ANY OTHER PACKAGES e.g. `pip install numpy jupyter`
* INSTALL ipykernel `conda install ipykernel`
* REGISTER THE KERNEL SPEC WITH JUPYTER: `ipython kernel install --user --name=newenv` YOU CAN PICK ANY NAME HERE -WHATEVER YOU WANT TO SHOW UP IN THE KERNEL.
* Now newenv will be displayed in your list of kernels (no need to restart Jupyter Notebook — just reload the page in your browser)
* When you want to un-register that kernel spec (remove the environment’s kernel from the list of available kernels) `jupyter kernelspec uninstall newenv`

# USING A GIVEN ENVIRONMENT TXT
* `git clone https://github.com/learn-co-curriculum/dsc-data-science-env-config.git`
* You need to start by navigating into this project folder. If you run pwd to print your working directory in your terminal, you should be inside the folder we cloned down.
* `conda env create -f mac_environment.yml`
* `conda init bash` to initialize a permanent shell 
* `conda activate learn-env`
* `conda env list`


## GIT BASICS
* **Git**: Git is a distributed version control system that tracks changes to files in a project. It allows developers to work on code independently, merge changes, and revert to previous versions.
* **GitHub**: GitHub is a web-based platform that hosts Git repositories. It provides collaboration features like issue tracking, pull requests, and project management tools. Developers use GitHub to share code, collaborate on projects, and contribute to open-source software.
* **Branches**: They represent an independent line of development, allowing you to work on different features, experiments, or fixes without affecting the main codebase. Multiple developers can work on different branches simultaneously, allowing for parallel development. 
Create a Branch: When you want to work on a new feature or fix a bug, you typically create a new branch in your local repository to isolate your changes. - Make Changes, Push Branch, Create a Merge Request, Review Process, Merge

***
* Create a New Git Repository "git_practice": Public + readme 
 -  Or create by using command line:
![Screenshot 2024-03-03 at 2 17 43 PM](https://github.com/erdemiraysu/ZooTask_CognitiveControl_Differences_inChildrenWhoStutter_usingERPs/assets/61121277/3736bfbf-1467-46d2-ac13-926bf3446fb8)
* Create a new directory for your repo by navigating to the appropriate directory

***
* `brew install git`
* Create a new folder `mkdir git_practice`
* Go to the folder: `cd git_practice`
* Initialize this folder as a git repository: `git init`
* Make a change in README.md and `git pull origin` to make sure the local and remote are in synch.
* Inside the folder directory `jupyter notebook` and manually add new and save OR
* Create a new file like this: `jupyter notebook <NotebookName>.ipynb`
* Stage changes: `git add .` (stage all changes)  or specific `git add XXXX.ipynb`
* Commit changes `git commit -m "added a new notebook"`
* Push changes to remote `git push`
* Check with `git status`
* If you ever manually delete something from remote repo, make sure to use `git pull` so that local and remote are still in synch. Git pull automatically merges the changes with your local branch. 

* See which branch you're in and all branches: `git branch`
* To see all remote and local branches `git branch -a` 
* Create new branch and checkout to that: `git checkout -b <new-branch-name>`
* Only checkout to that branch `git checkout <branch-name>`
* PUSH THE NEW BRANCH TO REMOTE REPO: Use this if you are pushing for the first time git push --set-upstream origin pyannote-praat-integration, for later pushes `git push` will be sufficient.

* Use git commit to permanently save changes to tracked files in your repository.
Use git stash to temporarily store changes that are not ready to be committed, allowing you to switch tasks or branches without losing your work.


***
***
***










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
***
* CLONE THE REPO ONCE AND THEN BEFORE CREATING A NEW BRANCH ONLY PULL
* NAVIGATE TO THE FOLDER TO THE CLONED REPO
* FETCH THE REPO: `git fetch` (download the latest changes from the remote repository into your local repository.)

`git fetch` downloads the changes to your local repository, but it does not modify your working files or merge the changes with your local branch. You can review the changes and decide if you want to merge them manually using `git merge`. 

`git pull` automatically merges the changes with your local branch.

`git fetch` is useful for downloading the latest changes without automatically merging them with your local branch, while `git pull` is useful for downloading and merging the changes automatically. It is generally recommended to use `git fetch` if you want to review the changes before merging them and use `git pull` if you are sure you want to merge the changes immediately.


## How to work on a branch and push:
***
* CREATE A NEW LOCAL BRANCH: `git checkout -b PyannoteTxt-PraatTextGrid-integration`
* MAKE THE CHANGES TO THE FILES:

The staging area is a place where you can review and prepare your changes before committing them to the repository. Adding files to the staging area allows you to selectively choose which changes you want to include in the next commit. This is useful when you have made changes to multiple files, but only want to commit some of them.

* STAGE THE CHANGES IN YOUR WORKING DIRECTORY FOR ALL FILES `git add .` OR
* STAGE THE CHANGES IN YOUR WORKING DIRECTORY FOR SPECIFIC FILES `git add 01-pyannote-diarization.ipynb` 02-txt-textgrid-transformation.ipynb Data` (You can add folders too) (you can use several `git add filename` commands separately too)
* COMMIT THE CHANGES: `git commit -m "commit message"` (If you added multiple files to the stage the commit message will be relevant for all of them)
* MAKE SURE YOU ARE ON THE BRANCH: `git branch`
* PUSH THE NEW BRANCH TO REMOTE REPO: Use this if you are pushing for the first time `git push --set-upstream origin pyannote-praat-integration`, for later pushes `git push` will be sufficient.

***
* If you want others to see the new branch, you can notify them to run `git fetch` to download the new branch to their local repository.
* (Git stash) if you have made changes to ignore otherwise commit them first. 
`git stash` is a command in Git that allows you to temporarily save your changes and revert your working directory to a clean state. This can be useful if you are working on a branch and need to switch to another branch without committing your changes, or if you have made changes that you are not ready to commit yet but need to work on something else.
`git stash save "stash message"`


## How to interact with someone else's branch? Let's say I need to rebuild docker container using the requirements.txt built by another person in a different branch
***
* GO TO THE REMOTE BRANCH - YOU NEED TO USE --track origin since you cannot see that branch locally yet `git checkout --track origin/docker_fixe`
* LIST THE FILES INCLUDING THE HIDDEN ONES `git ls -a`


## how to delete a file from remote repo and still be in synch
***
* Go to the branch on github, click on the file you need to delete: "Data" folder in this case.
* Using ... on the right hand corder click "delete directory"
* Make sure you are on the remote repo: `git branch`
* Pull the changes back to your local so you would still be able to add and commit: `git pull`
