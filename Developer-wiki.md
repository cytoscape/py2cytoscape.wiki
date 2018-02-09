### Notes

release/0.6.1 branch removed as it corresponds to commit c31a8b4

master branch removed as it corresponds to release 0.6.1 and has minimal differences in the `readme`s and `setup.py` in the develop branch

### Old release messages from `Readme.md`

* 7/16/2016: Version 0.6.0 release. Session Saving and loading API, Preset layout utility method, Numpy array support, Bug fixes.
* 9/1/2015: Version 0.5.0 release.  View utilities added.
* 6/27/2014: Version 0.4.3 release. Minor update version for Python 3.4.x.
* 6/26/2014: Version 0.4.2 release. Confirmed to work with cyREST 1.1.0.
* 6/23/2014: Version 0.4.1 release.  Graph utility modules have been updated.
* 6/4/2014: Version 0.4.0 release.  This is still in alpha.

### pypi

Create a with `~/.pypirc` with the following content:

```bash
[distutils]
index-servers =
  pypi
  pypitest

[pypi]
repository=https://upload.pypi.org/legacy/
username=<your username>
password=<your password>

[pypitest]
repository=https://testpypi.python.org/pypi
username=<your username>
password=<your password>
```

Make sure you have updated the version number in `setup.py`. 

Make a [new release](https://github.com/cytoscape/py2cytoscape/releases).

Register and upload to *pypi*:

```bash
python setup.py register -r pypi
python setup.py sdist upload -r pypi
```

Alternative:

```bash
python setup.py sdist
twine upload dist/*
```

## Read the Docs

Edit the respective file in the `docs` folder.

To preview your changes offline:

```bash
cd py2cytoscape
mkdocs build
cd site 
jekyll serve
```