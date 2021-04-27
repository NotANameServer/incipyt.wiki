# Virtual environment systems

## venv

```bash
python -m venv ${ENV_NAME}
source .${ENV_NAME}/bin/activate
```

## flit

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