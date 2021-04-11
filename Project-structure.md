# Refs
* [Few infos from the PyPA][1]
* More importantly, [its exemple project][2]

[1]: https://packaging.python.org/tutorials/packaging-projects/
[2]: https://github.com/pypa/sampleproject

# Default project structure (*NOT including opt-ins*## )
* package name
  * `.gitignore`
  * `LICENSE.txt`
  * `README.md`
  * `pyproject.toml`
  * package name
    * `__init__.py`
    * ... package content goes here ...
  * `tests`
    * `__init__.py`
    * ... tests go here ...

## Open questions

* No `setup.py`?
* What should we do about `setup.cfg`?
* How to include license file in wheels?
* Where do data files (eg. images) lie? How to include them?