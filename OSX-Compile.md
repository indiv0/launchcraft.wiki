Prerequisites
=============

* python 2.7
  * virtualenv
  * pip
* pyinstaller
  * upx

Setup
=====

Clone the project with Git:

    git clone git://github.com/Indiv0/launchcraft.git

Enter the cloned repository:

    cd launchcraft

Setup the virtualenv:

    virtualenv --python=python2.7 venv/

Activate the virtual environment:

    source venv/bin/activate

Install the requirements with PIP:

    pip install -r requirements

Copy the `cacert.pem` file from the `requests` module:

    cp venv/lib/python2.7/site-packages/requests/cacert.pem .

Package
=======

Package the app with `pyinstaller`:

    pyinstaller launchcraft.spec