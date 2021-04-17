# Build systems

### Workflow for packaging and installing

```python
python -m venv .env
source .env/bin/activate
python -m pip install --upgrade pip build
python -m build
python -m pip install --force-reinstall dist/test_package-0.0.1-py3-none-any.whl
```

## Flit

### pyproject.toml
```toml
[build-system]
requires = ["flit_core"]
build-backend = "flit_core.buildapi"

[project]
name = "test_package"
version = "0.0.1"
description = "Description"
readme = "README.md"
authors = [
  {name = "Tzu-Ping Chung", email = "hi@pradyunsg.me"}
]
maintainers = [
  {name = "Tzu-Ping Chung", email = "hi@pradyunsg.me"}
]
dependencies = [
  "httpx"
]
requires-python = ">=3.6"
classifiers = [
  "Development Status :: 1 - Planning",
  "Classifier: License :: OSI Approved :: GNU General Public License v3 (GPLv3)",
  "Programming Language :: Python",
  "Classifier: Programming Language :: Python :: 3",
  "Classifier: Programming Language :: Python :: 3.6",
  "Classifier: Programming Language :: Python :: 3.7",
  "Classifier: Programming Language :: Python :: 3.8",
  "Classifier: Programming Language :: Python :: 3.9",
  "Classifier: Programming Language :: Python :: 3.10"
]

[project.urls]
homepage = "example.com"
documentation = "readthedocs.org"
repository = "github.com"

[project.optional-dependencies]
dev = [
  "pytest"
]
```

### Resulting test_package-0.0.1.dist-info/METADATA
```
Metadata-Version: 2.1
Name: test_package
Version: 0.0.1
Summary: Description
Author-email: Tzu-Ping Chung <hi@pradyunsg.me>
Maintainer-email: Tzu-Ping Chung <hi@pradyunsg.me>
Requires-Python: >=3.6
Description-Content-Type: text/markdown
Classifier: Development Status :: 1 - Planning
Classifier: Classifier: License :: OSI Approved :: GNU General Public License v3 (GPLv3)
Classifier: Programming Language :: Python
Classifier: Classifier: Programming Language :: Python :: 3
Classifier: Classifier: Programming Language :: Python :: 3.6
Classifier: Classifier: Programming Language :: Python :: 3.7
Classifier: Classifier: Programming Language :: Python :: 3.8
Classifier: Classifier: Programming Language :: Python :: 3.9
Classifier: Classifier: Programming Language :: Python :: 3.10
Requires-Dist: httpx
Requires-Dist: pytest ; extra == "dev"
Project-URL: documentation, readthedocs.org
Project-URL: homepage, example.com
Project-URL: repository, github.com
Provides-Extra: dev

Content of README.md
cp ${PROJECT_ROOT}/LICENSE test_package-0.0.1.dist-info/LICENSE
```

## PDM

### pyproject.toml
```toml
[build-system]
requires = ["pdm-pep517"]
build-backend = "pdm.pep517.api"

[project]
name = "test_package"
version = "0.0.1"
description = "Description"
readme = "README.md"
authors = [
  {name = "Tzu-Ping Chung", email = "hi@pradyunsg.me"},
]
maintainers = [
  {name = "Tzu-Ping Chung", email = "hi@pradyunsg.me"}
]
dependencies = [
  "httpx"
]
requires-python = ">=3.6"
dynamic = ["classifiers"]
classifiers = [
  "Development Status :: 1 - Planning",
  "Classifier: License :: OSI Approved :: GNU General Public License v3 (GPLv3)",
  "Programming Language :: Python",
  "Classifier: Programming Language :: Python :: 3.10"
]

[project.urls]
homepage = "example.com"
documentation = "readthedocs.org"
repository = "github.com"

[project.optional-dependencies]
dev = [
  "pytest"
]
```

### Resulting test_package-0.0.1.dist-info/METADATA
```
Metadata-Version: 2.1
Name: test_package
Version: 0.0.1
Summary: Description
License: UNKNOWN
Author-email: Tzu-Ping Chung <hi@pradyunsg.me>
Maintainer-email: Tzu-Ping Chung <hi@pradyunsg.me>
Requires-Python: >=3.6
Classifier: Classifier: License :: OSI Approved :: GNU General Public License v3 (GPLv3)
Classifier: Classifier: Programming Language :: Python :: 3.10
Classifier: Development Status :: 1 - Planning
Classifier: Programming Language :: Python
Classifier: Programming Language :: Python :: 3
Classifier: Programming Language :: Python :: 3.6
Classifier: Programming Language :: Python :: 3.7
Classifier: Programming Language :: Python :: 3.8
Classifier: Programming Language :: Python :: 3.9
Requires-Dist: httpx
Provides-Extra: dev
Requires-Dist: pytest; extra == "dev"
Project-URL: documentation, readthedocs.org
Project-URL: homepage, example.com
Project-URL: repository, github.com
Description-Content-Type: text/markdown

Content of README.md
cp ${PROJECT_ROOT}/LICENSE test_package-0.0.1.dist-info/LICENSE
```


## Setuptools

### pyproject.toml
```toml
[build-system]
requires = [
  "setuptools",
  "wheel",
]
build-backend = "setuptools.build_meta"
```

### setup.cfg
```cfg
[metadata]
name = test_package
version = 0.0.1
description = Description
long_description = file: README.md
long_description_content_type = text/markdown
author_email = Tzu-Ping Chung <hi@pradyunsg.me>
maintainer_email = Tzu-Ping Chung <hi@pradyunsg.me> 
url = example.com
project_urls =
    Documentation = readthedocs.org
    Repository = github.com
classifiers =
    Development Status :: 1 - Planning
    Classifier: License :: OSI Approved :: GNU General Public License v3 (GPLv3)
    Programming Language :: Python
    Classifier: Programming Language :: Python :: 3
    Classifier: Programming Language :: Python :: 3.6
    Classifier: Programming Language :: Python :: 3.7
    Classifier: Programming Language :: Python :: 3.8
    Classifier: Programming Language :: Python :: 3.9
    Classifier: Programming Language :: Python :: 3.10

[options]
packages = test_package
python_requires = >=3.6
install_requires =
    httpx

[options.package_data]
* = data/*

[options.extras_require]
dev = pytest
```

### Resulting test_package-0.0.1.dist-info/METADATA
```
Metadata-Version: 2.1
Name: test-package
Version: 0.0.1
Summary: Description
Home-page: example.com
Author-email: Tzu-Ping Chung <hi@pradyunsg.me>
Maintainer-email: Tzu-Ping Chung <hi@pradyunsg.me>
License: UNKNOWN
Project-URL: Documentation, readthedocs.org
Project-URL: Repository, github.com
Platform: UNKNOWN
Classifier: Development Status :: 1 - Planning
Classifier: Classifier: License :: OSI Approved :: GNU General Public License v3 (GPLv3)
Classifier: Programming Language :: Python
Classifier: Classifier: Programming Language :: Python :: 3
Classifier: Classifier: Programming Language :: Python :: 3.6
Classifier: Classifier: Programming Language :: Python :: 3.7
Classifier: Classifier: Programming Language :: Python :: 3.8
Classifier: Classifier: Programming Language :: Python :: 3.9
Classifier: Classifier: Programming Language :: Python :: 3.10
Requires-Python: >=3.6
Description-Content-Type: text/markdown
Requires-Dist: httpx
Provides-Extra: dev
Requires-Dist: pytest ; extra == 'dev'

Content of README.md
cp ${PROJECT_ROOT}/LICENSE test_package-0.0.1.dist-info/LICENSE
```

## Poetry

### pyproject.toml
```toml
[build-system]
requires = ["poetry_core"]
build-backend = "poetry.core.masonry.api"

[tool.poetry]
name = "test_package"
version = "0.0.1"
description = "Description"
readme = "README.md"
authors = [
  "Tzu-Ping Chung <hi@pradyunsg.me>"
]
maintainers = [
  "Tzu-Ping Chung <hi@pradyunsg.me>"
]
homepage = "example.com"
documentation = "readthedocs.org"
repository = "github.com"
classifiers = [
  "Development Status :: 1 - Planning",
  "Classifier: License :: OSI Approved :: GNU General Public License v3 (GPLv3)",
  "Programming Language :: Python",
  "Classifier: Programming Language :: Python :: 3.10"
]

[tool.poetry.dependencies]
python = ">=3.6"
httpx = "*"

[tool.poetry.extras]
dev = [
  "pytest"
]

```

### Resulting test_package-0.0.1.dist-info/METADATA
```
Metadata-Version: 2.1
Name: test-package
Version: 0.0.1
Summary: Description
Home-page: example.com
License: UNKNOWN
Author: Tzu-Ping Chung
Author-email: hi@pradyunsg.me
Maintainer: Tzu-Ping Chung
Maintainer-email: hi@pradyunsg.me
Requires-Python: >=3.6
Classifier: Classifier: Programming Language :: Python :: 3.10
Classifier: Development Status :: 1 - Planning
Classifier: License :: OSI Approved :: GNU General Public License v3 (GPLv3)
Classifier: Programming Language :: Python
Classifier: Programming Language :: Python :: 3
Classifier: Programming Language :: Python :: 3.6
Classifier: Programming Language :: Python :: 3.7
Classifier: Programming Language :: Python :: 3.8
Classifier: Programming Language :: Python :: 3.9
Provides-Extra: dev
Requires-Dist: httpx
Project-URL: Documentation, readthedocs.org
Project-URL: Repository, github.com
Description-Content-Type: text/markdown

Content of README.md
cp ${PROJECT_ROOT}/LICENSE test_package-0.0.1.dist-info/LICENSE
```