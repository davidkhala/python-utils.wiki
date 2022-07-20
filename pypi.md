# package 
Python packages should also have short, all-lowercase names. The use of underscores is discouraged
## Publish
https://www.freecodecamp.org/news/how-to-create-and-upload-your-first-python-package-to-pypi/
1. python3 setup.py sdist
1. sudo pip3 install twine
1. [TODO] python3 -m twine upload --repository-url https://test.pypi.org/legacy/dist/* dist
