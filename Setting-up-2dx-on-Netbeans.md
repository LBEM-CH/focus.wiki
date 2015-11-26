This is a detailed version of how to use Netbeans with 2dx. IDE's like Netbeans provide cool features to develop code and also debug. Netbeans is really good with C++ projects. 2dx relies on CMAKE to generate makefiles and the GUI is based upon Qt5 (2dx Version 3.5.0+). This make it complicated to set it up normally on IDE. Here, all the required steps are detailed:

Note this tutorial was done with Netbeans version , Qt version 5.5.0 and cmake version 3.2.3
## 2dx dependencies
Also before proceeding further make sure that you have following required dependencies of 2dx:
* cmake
* git
* g++/gfortran/gcc
* qt5.x installed
* FFTW3F/FFTW3 with threading

## Setting up and installing 2dx
Get the latest 2dx code from github. Follow the instructions to install it via source.

## Get netbeans
Download Netbeans for C/C++ from https://netbeans.org/downloads/ depending on your platform  and install it.

## Set up 2dx on netbeans

* Open Netbeans -> File -> New Project -> C/C++ -> C/C++ Project with Existing sources. 
* After clicking Next you will be asked to provide a path for your project. Specify the correct path where the git source code was cloned.
* Make sure you DO NOT select "Automatic" in Select Configuration Mode. Choose "Custom" and the click Next.
* Check "Pre build step is required" 
* In Run in folder type:
/path/to/2dx/build
* Type custom cmake command:
cmake -DCMAKE_BUILD_TYPE=Debug ../
* Clicking on next will take you to Build actions
* The working directory should be: /path/to/2dx/build
* Clean command: make clean
* Build command: make -j1 install
