# package 
Python packages should also have short, all-lowercase names. The use of underscores is discouraged

## popular modules
- [requests](https://pypi.org/project/requests/)

### Package Management Tools
pip
- configured by requirements.txt
- default to global environment

pipenv
`pipenv` creates and manages it's own virtual environments in a project with/without an existing requirements.txt
- `>requirements.txt` by `pipenv requirements`
- `<requirements.txt`
poetry

flit

pdm
- cannot be recognized in Powershell
## Publish
https://www.freecodecamp.org/news/how-to-create-and-upload-your-first-python-package-to-pypi/

Community tools
- [flit](https://github.com/pypa/flit)
  - consume `pyproject.toml`
- [poetry](https://github.com/python-poetry/poetry) [requires Py3.7]
  - consume `pyproject.toml`
  - [install](https://python-poetry.org/docs/master/#installing-with-the-official-installer): `curl -sSL https://install.python-poetry.org | python3 -`
