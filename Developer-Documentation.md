## Embedding Libraries
All of the libraries that this module depends on have to be compiled into a zip file that can be imported. Below are the steps to generate the file that can then be placed in the `Libs` directory.

1. Install the python-dev package (on Ubuntu): `sudo apt-get install python-dev`
1. Install QIdle from the git repo via pip: `pip install --upgrade git+https://github.com/ColinDuquesnoy/QIdle.git`
2. Install the cadquery, pyqode.core, pyqode.qt and pyqode.python packages via pip: `pip install --upgrade cadquery pyqode.core pyqode.qt pyqode.python`
3. Run `python ./package_libraries.py gen` in the `Tools` directory.
4. Replace the libs.zip file in the Libs directory with the one that's generated.