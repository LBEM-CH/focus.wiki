This side describes how a new 2dx release is generated
 
1. Add all changes to the `changes.htm.in` file
2. Push to master branch
3. Do a release of this commit on Github
4. Wait until the new release is uploaded by the jenkins server nodes
5. Change the file names on focus webDav server subfolder `packages` from `***-dev-***` to `***-stable-***`
6. Put a new developmental version on Focus source code in CMakeLists.txt
7. Write a post to the mailing list (if needed)