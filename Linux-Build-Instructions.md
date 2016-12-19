In the directory percept/build-cmake, please see the README file.  There is a module file to set some paths, and three scripts setup.sh, get-tpls.sh and build-tpls.sh ("tpls" is short for third-party libraries).  Please have a look at these scripts, edit them as appropriate, and then execute setup.sh, then get-tpls.sh to download the required libraries and setup the structure for building.  Once you are satisfied that all libraries have been downloaded and set up properly, execute the build-tpls.sh script.

Note: you will need access to an MPI installation, such as OpenMPI, and Cmake (cmake.org).

Note: our build instructions derive from our colleagues' project, NaluCFD: [build instructions.](https://github.com/NaluCFD/Nalu/wiki/linux_rh6)