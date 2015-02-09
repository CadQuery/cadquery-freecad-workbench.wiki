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

# Troubleshooting

You may get a `No module named QtNetwork` error on Ubuntu based systems when you select the module in FreeCAD. If you do, run the following command line from a terminal to fix this issue.
```
sudo apt-get install python-pyside.qtnetwork
```