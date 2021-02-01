This page is mostly a reminder about how to release a new version of this module since I don't do it that often:

References: https://realpython.com/pypi-publish-python-package/

Here's the quick version:

Pre-requisites:
On a debian base host, ensure the python build dependencies are installed:
```
apt install python3-setuptools python3-wheel twine
```

Increment the version number in `setup.py` and commit

Build the new packages:
```
python3 setup.py sdist bdist_wheel
```

Test out uploading to test.pypi.org:
```
twine upload --repository-url https://test.pypi.org/legacy/ dist/*
```

Test out the updated module via the following:
```
pip install --index-url https://test.pypi.org/simple/ pylotoncycle
```

If everything looks good, upload to mainline pypi
```
twine upload dist/*
```
