# syntax
- Python packages name should also have short, all-lowercase names. The use of underscores is discouraged
  - It should match the Regex `^([A-Z0-9]|[A-Z0-9][A-Z0-9._-]*[A-Z0-9])$`
- Python packages can only be published as a bundle, the Project level. Project always include multiple packages.
- Python project doesn't have strict naming convention
- Python package downstream user can import Package, but not Project
- Python package extra only enclose dependencies, not source code.
  - Thus it cannot provide source code isolation
  - To wrap source code together with dependencies, you need to make it in an isolated pyproject.


# Popular modules
- [pendulum: Python datetimes made easy](https://pendulum.eustace.io/)
- [pipe](https://towardsdatascience.com/write-clean-python-code-using-pipes-1239a0f3abf5)
- [box](https://pypi.org/project/python-box/) : let python dictionaries with advanced dot notation access
  - [source](https://github.com/cdgriffith/Box)
  - light weighted pydantic


For visualization
- matplotlib, plotly, and seaborn

For data science
- SciPy and scikit-learn
## `hydra-core`
> create a hierarchical configuration by composition and override it through config files and the command line.
- [source](https://github.com/facebookresearch/hydra)
- [doc](https://hydra.cc/docs/intro/)
- [no news since 2023-02-22](https://github.com/facebookresearch/hydra/blob/main/NEWS.md)
# pypi
- [No unpublish](https://pypi.org/help/#file-name-reuse): PyPI does not allow for a filename to be reused, even once a project has been deleted and recreated.
- pip package installation is case-insensitive and treats underscores and hyphens equivalently.
- [No download statistics](https://packaging.python.org/en/latest/guides/analyzing-pypi-package-downloads/)
  - Alternatively: project [linehaul](https://github.com/pypi/linehaul-cloud-function) feed the PyPI public BigQuery dataset via Google Cloud Functions.