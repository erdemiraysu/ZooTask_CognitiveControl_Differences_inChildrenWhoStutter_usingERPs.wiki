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