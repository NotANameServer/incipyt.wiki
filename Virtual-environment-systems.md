# Virtual environment systems

## venv

```bash
python -m venv ${ENV_NAME}
source .${ENV_NAME}/bin/activate
```

## flit

### Pipfile
```
[[source]]
url = "https://pypi.org/simple"
verify_ssl = true
name = "pypi"

[packages]

[dev-packages]

[requires]
```

```bash
pipenv --python ${VERSION}
pipenv install
```
REQUIRES pyproject.toml

## poetry

```bash
poetry env use ${VERSION}
poetry install
```
REQUIRES pyproject.toml