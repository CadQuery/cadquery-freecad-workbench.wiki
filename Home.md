# The CadQuery Module for FreeCAD

This module for FreeCAD is the fastest and easiest way to get started with CadQuery. 

If you're a user, please read on below to get started. If you're a developer, you might want to have a look at the [Developer Documentation](https://github.com/jmwright/cadquery-freecad-module/wiki/Developer-Documentation).

# Installation

**Requires FreeCAD 0.14 or newer**

Click the *Download ZIP* button for this project, extract the zip file, and copy the `CadQuery` directory to FreeCAD's `Mod` directory on your system. The module is implemented completely in Python so it should just work the next time you start FreeCAD. Some typical `Mod` directory locations are as follows.

***Linux***
* /usr/lib/freecad/Mod
* /usr/local/lib/freecad/Mod

***Windows***
* C:\Program Files\FreeCAD 0.14\Mod
* C:\Program Files (x86)\FreeCAD 0.14\Mod

***Mac***
* /Applications/FreeCAD.app/Contents/Mod
* /Applications/FreeCAD.app/Mod

# Getting Started

Once you have installed the module and started FreeCAD, you should see a CadQuery entry in the Workbenches pull down list.

[[images/CadQuery_In_Workbenches_Menu.png]]

Once you have selected the CadQuery workbench, a CadQuery menu will appear in the menu bar.

[[images/CadQuery_Main_Screen_and_Window.png]]

The menu options are as follows.
* New Script - Starts a new CadQuery script for you, using a template to help get you started.
* Open Script - Allows you to open a CadQuery script that was previously created.
* Save Script - Saves the current CadQuery script to disk. Presents you with a Save-As dialog if this is the first time saving the file.
* Save Script As - Allows you to save a copy of your script with a different name.
* Close Script - Closes the current CadQuery script and removes it from the code and 3D views.
* Examples (sub-menu) - Holds a list of all the CadQuery examples that are bundled with this module. They're a great tool for learning CadQuery.
* Execute Script - Takes the code in your script and executes it to generate geometry in the 3D view.
* Clear Output - Clears all output from the Report View. This comes in handy during a heavy script debugging session.

# Troubleshooting

You may get a `No module named QtNetwork` error on Ubuntu based systems when you select the module in FreeCAD. If you do, run the following command line from a terminal to fix this issue.
```
sudo apt-get install python-pyside.qtnetwork
```