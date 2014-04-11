The development of 2dx started back in 2005. The aim was to provide the community with a user friendly software package for the image processing of 2D-Electron Crystallography. MRC software package which was written in FORTRAN had many useful functions already written. It all started with merging these packages in a nice GUI program. Today 2dx has a nice looking GUI application, developed in Qt4 which can be operated using Macintosh/Ubuntu/Fedora machines. The source code still has FORTRAN packages from MRC software.

The source code provided on github is divided in the following directories:

* **`2dx_merge`**: contains all the Qt4 related files for 2dx_merge
* **`2dx_image`**: contains all Qt4 related files for 2dx_image
* **`2dx_logbrowser`**: contains Qt4 related files for the GUI log browser that appears when the logfile is opened in a different window
* **`kernel`**:
    * `kernel/mrc/source/`: contains all the functionality files required for the project
    * `kernel/config/`: contains all the files for configuration of parameters. If a parameter is to be added, this would be the the place to edit. Specifically it contains the file called `2dx_master.cfg` contains all the parameter information
    * `kernel/proc`: contains all the scripts which are run while processing the things in the software
    * `kernel/2dx{image,merge}/scripts-{std,custom}`: contains all the scripts which one sees in the GUI