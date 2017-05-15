Change the version in setup.py and add a Git tag. Then

    python setup.py sdist
    python setup.py bdist_wheel
    twine upload dist/*


* https://packaging.python.org/distributing/
* https://pip.pypa.io/en/stable/reference/pip_install/#requirements-file-format
* https://packaging.python.org/requirements/
* https://glyph.twistedmatrix.com/2016/08/python-packaging.html
* https://caremad.io/posts/2013/07/setup-vs-requirement/
* https://blog.ionelmc.ro/2014/05/25/python-packaging/