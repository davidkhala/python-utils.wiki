

# pip
- consume `requirements.txt`
- default to global environment

# [poetry](https://python-poetry.org/)
- [github](https://github.com/python-poetry/poetry)
- requires Py3.7
- consume `pyproject.toml`
- Recommended by [numpy](https://numpy.org/install/#alternative-if-you-prefer-pippypi)
  > Use Poetry as the most well-maintained tool that provides a dependency resolver and environment management capabilities in a similar fashion as conda does.


# pipenv
`pipenv` creates and manages it's own virtual environments in a project with/without an existing requirements.txt
- `>requirements.txt` by `pipenv requirements`
- `<requirements.txt`



# [flit](https://github.com/pypa/flit)
- consume `pyproject.toml`

# pdm
- [cannot be recognized in Powershell](https://github.com/davidkhala/python-utils/issues/1)

```
# install
curl -sSL https://raw.githubusercontent.com/pdm-project/pdm/main/install-pdm.py | python3 -

# uninstall
curl -sSL https://raw.githubusercontent.com/pdm-project/pdm/main/install-pdm.py | python3 - --remove
```
