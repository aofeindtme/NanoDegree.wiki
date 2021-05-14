##Links

[Jupyter/IPython Notebook Quick Start Guide](https://jupyter-notebook-beginner-guide.readthedocs.io/en/latest/index.html)

## Installation
**Check** if conda is installed

 - `conda --version`

If you get an error, install conda first

**Install** Jupyter

 - `conda install jupyter notebook`

or

 - `conda install -c conda-forge notebook`

**Run** the notebook

 - `jupyter notebook`

**Launching** notebook server and save the `.ipynb`files at the choosen destination

 - `cd <directory_path>`

 - `pwd`

 - `jupyter notebook`

**Install** conda package

 - `conda install nb_conda`

**Magic Keywords**

[Magic Keywords](https://ipython.readthedocs.io/en/stable/interactive/magics.html)

**Timing code**
At some point, you'll probably spend some effort optimizing code to run faster. Timing how quickly your code runs is essential for this optimization. You can use the `timeit` magic command to time how long it takes for a function to run, like so:

![magic-timeit](https://github.com/aofeindtme/NanoDegree/blob/main/magic-timeit.png)

If you want to time how long it takes for a whole cell to run, you’d use `%%timeit` like so:


![magic-timeit2](https://github.com/aofeindtme/NanoDegree/blob/main/magic-timeit2.png)
