Prerequisites
=============

* pyinstaller
  * upx
* python 2.7
  * virtualenv
  * setuptools

Setup
=====

Setup the development environment:

    make venv

Package
=======

Ensure the working directory is clean:

    make clean

Package the app with `pyinstaller`:

    make

Install
=======

Ensure you have installed the Minecraft launcher.

### Script:

Update `config.py` as needed.

Use the following command to create the Minecraft profile:

    make run

### Executable:

Run the packaged/supplied `launchcraft` executable.

Play
====

Launch minecraft.

Select your minecraft profile, enter `Edit Profile`.

Change `Use Version:` to `release indiv0`.

Save the profile.

Enjoy the game!