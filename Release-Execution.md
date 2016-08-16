This side describes how a new 2dx release is generated

1. Upgrade the version number in the top-level `CMakeLists.txt` file. 
2. Add all changes to the `changes.htm.in` file.
3. Edit the mac-package about file
4. Run the build all script locally on your machine (do an out-of-binary installation)
5. Push to master branch
6. Wait until the new release is online and then upload the newly generated `changes.htm` file to the 2dx server [changes.htm on 2dx server](http://www.2dx.unibas.ch/documentation/2dx-software/version-change-log)
8. Write a post to the mailing list
