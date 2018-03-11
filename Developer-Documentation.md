## Embedding Libraries
All of the libraries that this module depends on have to be compiled into a zip file that can be imported. Below are the steps to generate the file that can then be placed in the `Libs` directory.

1. Install the python-dev package (on Ubuntu): `sudo apt-get install python-dev`
2. Install pip (if needed): `sudo apt-get install python-pip`
3. Install git (if needed): `sudo apt-get install git`
4. Install QIdle from the git repo via pip: `pip install --upgrade git+https://github.com/ColinDuquesnoy/QIdle.git`
5. Install pyflakes via pip: `pip install --upgrade pyflakes`
6. Install the cadquery, pyqode.core, pyqode.qt and pyqode.python packages via pip: `pip install --upgrade cadquery pyparsing pint frosted pyqode.core pyqode.qt pyqode.python pyqode.rst pyqode.json qdarkstyle qcrash binaryornot coloredlogs colorama`
7. Run `python ./package_libraries.py gen` in the `Tools` directory.
8. Replace the libs.zip file in the Libs directory with the one that's generated.

## Compiling the Qt Resource File (For The CadQuery Logo)

1. Install the PySide development tools: `sudo apt-get install pyside-tools`
2. `cd` into the root directory of this module/workbench.
3. Run the following command: `pyside-rcc ./CQGui/Resources/CadQuery.qrc -o CadQuery_rc.py`

## Future Enhancements

### Configuration File Settings

* Select a light or dark theme
* Set default directory for open/save dialogs
* ParametricParts.com user name
* Enable/disable experimental code. This would allow us to experiment with more difficult and far reaching features without affecting the non-power users, like adding CQ code to the editor by clicking a button in the GUI.
* Automatic save on execute
* Automatically reload from disk without prompting
* Automatically execute on reload
* User defined paths to the FreeCAD library. Matching feature request is [here](https://github.com/jmwright/cadquery-freecad-module/issues/48). 

### UI Features

* From [issue 28](https://github.com/jmwright/cadquery-freecad-module/issues/28) - Add a way to highlight the objects matched by a selector.
* From [issue 28](https://github.com/jmwright/cadquery-freecad-module/issues/28) - Add a way to visualize the negative space in a cut (something like openscad's debug operator).
* From [issue 28](https://github.com/jmwright/cadquery-freecad-module/issues/28) - Some limited mouse interaction; use to generate a direction selector based on the current view, for example.
* From [issue 19](https://github.com/jmwright/cadquery-freecad-module/issues/19) - Add interactive parameters like there are on ParametricParts.com.