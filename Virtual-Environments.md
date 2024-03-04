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


## DOCKER
* Access the Docker Container: `docker exec -it <container_name_or_id> bash`
`docker exec -it 448ff178ab005d625a9519967d5c84770775cdbe00107399ae3fe64c8a9bb3fd bash`

* Install the python3-venv Package: Inside the container's shell, install the python3-venv package using apt:
`apt update`
`apt install python3-venv`

* Create a virtual environment: `python3 -m venv myenv`
* Activate the Virtual Environment: `source myenv/bin/activate`
* Install Packages: `pip install package_name`
* Verify Installation: `pip list | grep praatio`
* Exit the Virtual Environment and Container: `deactivate`
* Exit the container's shell by running: `exit`

* Activate the Virtual Environment: `source /path/to/your/virtual/environment/bin/activate`
* Open Visual Studio Code from the Terminal: `code .`