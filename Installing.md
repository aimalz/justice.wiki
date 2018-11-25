# OS X / Linux / etc.

## Python version

As of 2018-09, use Python 3.6. Python 3.7 is incompatible with gpy and TensorFlow.

## venv setup

You probably want to work in a virtualenv. Example:

```sh
> python3 --version
Python 3.6.6
> python3 -m pip install -U virtualenv
> python3 -m virtualenv ~/bin/venv3
> source ~/bin/venv3/bin/activate
(venv3) > python --version
Python 3.6.6
(venv3) > which python pip
.../bin/venv3/bin/python
.../bin/venv3/bin/pip
```

## Packages

Install TensorFlow first since it is picky about the version of numpy,

```sh
pip install tensorflow
```

Then install these packages,

```sh
pip install autopep8 bcolz ipython jupyter matplotlib numexpr pandas pytest scipy yapf corner
```

Then these more expensive packages

```sh
pip install astropy --no-deps
pip install george
pip install gatspy
```

After installing Jupyter make sure the python3 kernel exists by running,

```sh
python -m ipykernel install --user
```

To download the paztronomer data (needed for some tests), run
```
python -m justice.datasets.download_data
```