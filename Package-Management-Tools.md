# Package Management Tools

## pip
- consume `requirements.txt`
- default to global environment

## pipenv
`pipenv` creates and manages it's own virtual environments in a project with/without an existing requirements.txt
- `>requirements.txt` by `pipenv requirements`
- `<requirements.txt`

## [poetry](https://python-poetry.org/)
- [github](https://github.com/python-poetry/poetry)
- requires Py3.7
- consume `pyproject.toml`
- Recommended by [numpy](https://numpy.org/install/#alternative-if-you-prefer-pippypi)
  > Use Poetry as the most well-maintained tool that provides a dependency resolver and environment management capabilities in a similar fashion as conda does.


## [flit](https://github.com/pypa/flit)
- consume `pyproject.toml`

## pdm
- cannot be recognized in Powershell

```
# install
curl -sSL https://raw.githubusercontent.com/pdm-project/pdm/main/install-pdm.py | python3 -

# uninstall
curl -sSL https://raw.githubusercontent.com/pdm-project/pdm/main/install-pdm.py | python3 - --remove
```




## Publish
- https://www.freecodecamp.org/news/how-to-create-and-upload-your-first-python-package-to-pypi/
- [Twine](https://twine.readthedocs.io/en/stable/)
  - utility for publishing Python packages to [PyPI](https://pypi.org/)



