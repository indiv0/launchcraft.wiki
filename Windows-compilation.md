Prerequisites
=============

* pyinstaller
  * upx
* python 2.7
  * virtualenv
  * setuptools

In order to be able to use `PyInstaller` on Windows (to package the script as a `.exe`), you must also get `[pywin32](http://sourceforge.net/projects/pywin32)`.

Setup
=====

Install the dependencies for this script:

    pip install -r requirements

Create a virtualenv:

    virtualenv --python=python.exe venv

Activate the virtualenv:

    venv\Scripts\activate.bat

Copy `cacert.pem` from `venv\Lib\python2.7\site-packages\certifi\cacert.pem` to the application's root directory.

Package
=======

Windows
-------

Execute `pyinstaller` to package the script:

    pyinstaller launchcraft.spec