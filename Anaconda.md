Commands are `commands`

Examples are _`examples`_


## Basis

**Check** the installed Anconda packages:

 - `conda list`


**Update** packages

 - `conda upgrade conda`

 - `conda upgrade --all`


## PIP
**Check** if PIP is installed

 - `pip --version`


**Install** PIP

 - `conda install pip`


## Packages
**Install** packages

 - `conda install PACKAGE_NAME(s)`

**Remove** packages

 - `conda remove PACKAGE_NAME(s)`


**Search** for packages with `*` in the search term if you are not sure about the correct name.

 - `conda search *SEARCH_TERM*`

 - `conda search '*SEARCH_TERM*'`


## Enviroments
**Create** an enviroment

 - `conda create -n ENV_NAME python=X.X PACKAGE_NAME(s)`

 - _`conda create -n my_env python=3.7 numpy Keras`_

 - _`conda create -n py3_env python=3`_

 - _`conda create -n py2_env python=2`_

**Entering (Activate)** an environment

 - `conda activate ENV_NAME`

**Check** in which enviroment I am
It will be written in the terminal prompt like:

 - `(my_env) ~ $`

**List the Installed Packages** in the Current Environment

 - `conda list`

**Deactivate** an Environment

 - `conda deactivate`

**Saving** and **loading** environments

 - `conda env export`

 - `conda env export > environment.yaml`

The enviroment could be shared using Github from here.

**Create** an environment from the environment.yaml

 - `conda env create -f environment.yaml`


**Listing** environments

 - `conda env list`

 - `conda info --envs`


**List** the packages inside an environment
...if the environment is not activated

 - `conda list -n env_name`

...if the environment is activated

 - `conda list`

... to see if a specific package, say `scipy` is installed in an environment

 - `conda list -n env_name scipy`

**Removing** an environment

 - `conda env remove -n env_name`

**Sharing** Environments

`conda env export > environment.yaml`

When sharing your code on GitHub, it's good practice to make an environment file and include it in the repository.


