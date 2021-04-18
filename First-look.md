# `pip init`

###### tags: `NaN` `python`

## Useful Links

#### PEP

* [PEP 8 -- Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/)
* [PEP 257 -- Docstring Conventions](https://www.python.org/dev/peps/pep-0257/)
* [PEP 301 -- Package Index and Metadata for Distutils](https://www.python.org/dev/peps/pep-0301/)
* [PEP 405 -- Python Virtual Environments](https://www.python.org/dev/peps/pep-0405/)
* [PEP 440 -- Version Identification and Dependency Specification](https://www.python.org/dev/peps/pep-0440/)
* [PEP 484 -- Type Hints](https://www.python.org/dev/peps/pep-0484/)
* [PEP 503 -- Simple Repository API](https://www.python.org/dev/peps/pep-0503/)
* [PEP 508 -- Dependency specification for Python Software Packages](https://www.python.org/dev/peps/pep-0508/)
* [PEP 517 -- A build-system independent format for source trees](https://www.python.org/dev/peps/pep-0517/)
* [PEP 518 -- Specifying Minimum Build System Requirements for Python Projects](https://www.python.org/dev/peps/pep-0518/)
* [PEP 566 -- Metadata for Python Software Packages 2.1](https://www.python.org/dev/peps/pep-0566/)
* [PEP 582 -- Python local packages directory](https://www.python.org/dev/peps/pep-0582/)
* [PEP 621 -- Storing project metadata in pyproject.toml](https://www.python.org/dev/peps/pep-0621/)

#### Outils quasi-standards *de facto*

* Virtual environment
    * [venv](https://docs.python.org/3/tutorial/venv.html)
    * [Virtualenv](https://virtualenv.pypa.io/en/latest/)
    * [Simple Python Version Management: pyenv](https://github.com/pyenv/pyenv)
    * [Pew - Python Env Wrapper](https://github.com/berdario/pew)
* [git](https://git-scm.com/)
* [Packaging Python Projects](https://packaging.python.org/tutorials/packaging-projects/)
    * [twine](https://twine.readthedocs.io/en/latest/)
    * [setuptools](https://setuptools.readthedocs.io/en/latest/index.html)
    * [flit](https://flit.readthedocs.io/en/latest/)
* Dependencies:
    * [Poetry](https://python-poetry.org/)
    * [Pipenv: Python Development Workflow for Humans](https://pipenv.pypa.io/en/latest/#)
    * [PDM - Python Development Master](https://pdm.fming.dev/)
* [Sphinx](https://www.sphinx-doc.org/en/master/)
    * [pydocstyle - docstring style checker](http://www.pydocstyle.org/en/latest/)
    * [doc8](https://github.com/pycqa/doc8)
* Tests
    * [unittest — Unit testing framework](https://docs.python.org/3/library/unittest.html)
    * [pytest](https://docs.pytest.org/en/latest/)
    * [Vulture - Find dead code](https://github.com/jendrikseipp/vulture)
    * [tox: standardize testing in Python](https://tox.readthedocs.io/en/latest/)
    * [Nox: Flexible test automation](https://nox.thea.codes/en/stable/)
* [Black: The Uncompromising Code Formatter](https://black.readthedocs.io/en/stable/index.html)
* Linter and checker
    * [Flake8: Your Tool For Style Guide Enforcement](https://flake8.pycqa.org/en/latest/)
    * [FlakeHell](https://flakehell.readthedocs.io/index.html)
    * [Pyflakes](https://github.com/pycqa/pyflakes)
    * [Pylint](https://www.pylint.org/)
    * [pycodestyle](https://pycodestyle.pycqa.org/en/latest/)
    * [mypy](http://www.mypy-lang.org/)
    * [Jedi](https://jedi.readthedocs.io/en/latest/index.html)
* Shell and Notebook
    * [IPython](https://ipython.readthedocs.io/en/stable/)
    * [Project Jupyter](https://jupyter.org/)


## Description

#### Flux operationel

* VCS init:
    * [git --fast-version-control](https://git-scm.com/)
    ```shell
    git init
    git add
    git commit
    git remote add
    ```
    * [Mercurial SCM](https://www.mercurial-scm.org/)
    ```shell
    hg init
    hg add
    hg commit
    cat .hg/hgrc
    ```
    * [Apache Subversion](https://subversion.apache.org/)
    * [Bazaar](https://bazaar.canonical.com/en/)
* Virtuel env creation
    * [venv](https://docs.python.org/3/tutorial/venv.html)
    ```python
    venv.EnvBuilder().create()
    ```
    * [Virtualenv](https://virtualenv.pypa.io/en/latest/)
    ```python
    virtualenv.cli_run()
    ```
    * [Simple Python Version Management: pyenv](https://github.com/pyenv/pyenv)
    ```python
    venv.EnvBuilder().create() #Si venv
    virtualenv.cli_run()       #Si Virtualenv
    ```
    * [Pew - Python Env Wrapper](https://github.com/berdario/pew)
    ```shell
    pew new
    ```
    * [Poetry](https://python-poetry.org/)
    ```shell
    poetry init
    ```
    * [Pipenv: Python Development Workflow for Humans](https://github.com/pypa/pipenv)
    ```shell
    pipenv install
    ```
* Dependencies management:
    * [Poetry](https://python-poetry.org/)
    ```shell
    cat pyproject.toml
    ```
    * [Pipenv: Python Development Workflow for Humans](https://pipenv.pypa.io/en/latest/#)
    ```shell
    pipenv install
    ```
* Classifier PEP301
    * [trove-classifiers](https://github.com/pypa/trove-classifiers)
    ```shell
    pip install trove-classifiers
    cat pyproject.toml
    ```
* Changelog
    * [keep a changelog](https://keepachangelog.com/en/1.0.0/)
* Formater:
    * [Black: The Uncompromising Code Formatter](https://black.readthedocs.io/en/stable/index.html)
    ```shell
    pip install black
    cat pyproject.toml
    ```
* Analysers:
    * Check PEP8
        * [Flake8: Your Tool For Style Guide Enforcement](https://flake8.pycqa.org/en/latest/)
        ```shell
        pip install flake8
        pip install pyproject-flake8 #Temporaire
        pip install flake8-bugbear #Optionnel
        cat .flake8
        cat setup.cfg
        cat tox.ini
        cat pyproject.toml #pyproject-flake8 
        ```
        * [pycodestyle](https://pycodestyle.pycqa.org/en/latest/)
        ```shell
        pip install pycodestyle
        cat setup.cfg
        cat tox.ini
        ```
        * [FlakeHell](https://flakehell.readthedocs.io/index.html)
        ```shell
        pip install flakehell
        pip install flake8-bugbear #Optionnel
        cat pyproject.toml
        ```
        * [Pylint](https://www.pylint.org/)
        ```shell
        pip install pylint
        cat pylintrc
        cat .pylintrc
        cat pyproject.toml
        cat setup.cfg
        ```
    * Static analysis
        * [Pylint](https://www.pylint.org/)
        ```shell
        pip install pylint
        cat pylintrc
        cat .pylintrc
        cat pyproject.toml
        cat setup.cfg
        ```
        * [Pyflakes](https://github.com/pycqa/pyflakes)
        ```shell
        pip install pyflakes
        ```
        * [Jedi](https://jedi.readthedocs.io/en/latest/index.html)
        ```shell
        pip install jedi
        ```
    * Type analyseur
        * [mypy](http://www.mypy-lang.org/)
        ```shell
        pip install mypy
        cat mypy.ini
        cat .mypy.ini
        cat setup.cfg
        ```
* Tests:
    * Unitaires et cas d'usage
        * [unittest — Unit testing framework](https://docs.python.org/3/library/unittest.html)
        * [nose2](https://docs.nose2.io/en/latest/index.html)
        ```shell
        pip install nose2
        cat unittest.cfg 
        cat nose2.cfg
        cat pyproject.toml #Issue 452
        ```
        * [pytest](https://docs.pytest.org/en/latest/)
        ```shell
        pip install pytest
        cat pytest.ini
        cat pyproject.toml
        cat tox.ini
        cat setup.cfg
        ```
        * [Ward: A testing framework for Python 3.6 and beyond](https://wardpy.com/)
        ```shell
        pip install ward
        cat pyproject.toml
        ```
        * [doctest — Test interactive Python examples](https://docs.python.org/3/library/doctest.html)
    * Performances
        * [pytest-benchmark](https://pytest-benchmark.readthedocs.io/en/stable/)
        ```shell
        pip install pytest-benchmark
        cat pytest.ini
        cat pyproject.toml
        cat tox.ini
        cat setup.cfg
        ```
    * Coverage
        * [nose2](https://docs.nose2.io/en/latest/index.html)
        ```shell
        pip install nose2[coverage_plugin]
        cat unittest.cfg 
        cat nose2.cfg
        cat pyproject.toml #Issue 452
        ```
        * [pytest-cov](https://pytest-cov.readthedocs.io/en/latest/)
        ```shell
        pip install pytest-cov
        cat pytest.ini
        cat pyproject.toml
        cat tox.ini
        cat setup.cfg
        ```
        * [Vulture - Find dead code](https://github.com/jendrikseipp/vulture)
        ```shell
        pip install vulture
        cat pyproject.toml
        ```
    * Automation
        * [tox: standardize testing in Python](https://tox.readthedocs.io/en/latest/)
        ```shell
        pip install tox
        pip install tox-pyenv #Optionnel
        cat pyproject.toml
        cat tox.ini
        cat setup.cfg
        ```
        * [Nox: Flexible test automation](https://nox.thea.codes/en/stable/)
        ```shell
        pip install nox
        pip install nox-poetry #Optionnel
        cat noxfile.py
        ```
* Documentation:
    * Checker PEP257
        * [pydocstyle - docstring style checker](http://www.pydocstyle.org/en/latest/)
        ```shell
        pip install pydocstyle
        cat setup.cfg
        cat tox.ini
        cat .pydocstyle
        cat .pydocstyle.ini
        cat .pydocstylerc
        cat .pydocstylerc.ini
        ```
    * Checker .rst
        * [doc8](https://github.com/pycqa/doc8)
        ```shell
        pip install doc8
        cat doc8.ini
        cat tox.ini
        cat pep8.ini
        cat setup.cfg
        cat pyproject.toml #commit adfd81728964cea41554de0cd664a9c16b6081d3
        ```
    * Production
        * [Sphinx](https://www.sphinx-doc.org/en/master/)
        ```shell
        pip install sphinx
        pip install breathe m2r2 sphinx-rtd-theme sphinxcontrib-apidoc #Optionnel
        sphinx-quickstart
        cat conf.py
        ```
    * Deployment
        * [Read the Docs: Documentation Simplified](https://docs.readthedocs.io/en/stable/)
        ```shell
        cat .readthedocs.yaml
        ```
* Automatic hooks
    * [pre-commit: A framework for managing and maintaining multi-language pre-commit hooks.](https://pre-commit.com/)
    ```shell
    pip install pre-commit
    cat .pre-commit-config.yaml
    ```
* Deployment -- [Packaging Python Projects](https://packaging.python.org/tutorials/packaging-projects/):
    * Compilation:
        * [setuptools](https://setuptools.readthedocs.io/en/latest/index.html)
        ```shell
        cat setup.cfg
        cat pyproject.toml
        ```
        * [Poetry](https://python-poetry.org/)
        ```shell
        cat pyproject.toml
        ```
    * Packaging
        * [setuptools](https://setuptools.readthedocs.io/en/latest/index.html)
        ```shell
        cat setup.cfg
        cat pyproject.toml
        ```
        * [Poetry](https://python-poetry.org/)
        ```shell
        cat pyproject.toml
        ```
        * [flit](https://flit.readthedocs.io/en/latest/)
        ```shell
        pip install flit
        cat pyproject.toml
        ```
    * Deployment
        * [twine](https://twine.readthedocs.io/en/latest/)
        ```shell
        pip install twine
        ```
        * [Poetry](https://python-poetry.org/)
        ```shell
        cat pyproject.toml
        ```
        * [flit](https://flit.readthedocs.io/en/latest/)
        ```shell
        pip install flit
        cat pyproject.toml
        ```