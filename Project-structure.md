# Default project structure (*NOT including opt-ins*)
* project name/
  * `.git/`
  * `.gitignore`
  * `LICENSE.txt`
  * `README.md`
  * `pyproject.toml` *contains build (`[build-system]`) and tools config*
  * `setup.cfg` *contains project-related data (`[metadata]`, `[options]`)*
  * `setup.py` *contains `setuptools.setup()` for editable installs*
  * package name/
    * `__init__.py`
    * `assets/`
      * ... non-code files go here ... 
    * ... package content goes here ...
  * `tests/`
    * `__init__.py`
    * ... tests go here ...
  * `venv/`
  * `docs/` *depends if we provide a doc generation tool as opt-out*
    * ... documentation goes here ...

# Refs
* [Few infos from the PyPA][1]
* More importantly, [its exemple project][2]

[1]: https://packaging.python.org/tutorials/packaging-projects/
[2]: https://github.com/pypa/sampleproject
