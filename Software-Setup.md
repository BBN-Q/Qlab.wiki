# Installation instructions
## APS Driver

Download the latest `aps-release-vX.X.zip` file from the downloads tab in the repository. To use these drivers outside of the Qlab suite, you simply need to add the relevant paths to your MATLAB or python code.

To add the APS driver to an existing Qlab installation, download the same `aps-release-vX.X.zip` file. Copy the `bitfiles` directory to `QLABROOT/hardware/APS/` and copy `libaps-cpp/build32` and `libaps-cpp/build64` to `QLABROOT/hardware/APS/libaps-cpp/`.

## Full Qlab suite

See the front page of the Qlab repo.

# Requirements and Dependencies
## General Requirements

* The full Qlab suite requires Matlab >= 2011a. If you are only using the APS code, 2010a or later will do.
* The APS GUI requires, Python 2.7 or newer (has not been tested on Python 3) and the following packages: [PySide][1] and h5py. You also need a recent version of [Qt](http://qt-project.org/downloads) (we test with Qt 4.8.x).

On Windows platforms you can satisfy most of the python requirements with [Python(x,y)](http://code.google.com/p/pythonxy/). You need to elect to install h5py during Python(x,y)'s installer. Unfortunately, Python(x,y) does not bundle [PySide][1], so that needs to be downloaded and installed separately.

## libaps Driver
All platforms:
* FTDI driver installed

Windows:
* MinGW build of HDF5 libraries: hdf5.a and hdf5_cpp.a 
* libwinpthread-1.dll 
* libstdc++-6.dll
* LIBGCC_S_SJLJ-1.DLL 

OS X:
* Clang build of HDF5 libraries.
 
# Building and Packaging Instructions

## Windows 

We use the mingw-builds distribution for the latest and greatest gcc built using the [MinGW-w64 project](http://mingw-w64.sourceforge.net/).  We use either MSYS or Cygwin to provide a POSIX environment for building in. 

1. [Download](http://sourceforge.net/projects/mingwbuilds/files/mingw-builds-install/mingw-builds-install.exe/download) and install the latest mingw-builds distributions using the GUI installer. There a good explanation of the different versions [here](http://mingw-w64.sourceforge.net/download.php) but we use SEH exceptions and and posix threads for C++11 threading. 
2. For using MSYS [download](https://sourceforge.net/projects/mingw/files/latest/download) the latest MinGW gui installer and install the msys-base package.  Don't bother installing the mingw package as we will use the mingw-builds compiler from above. 
 

### HDF5

HDF5 is a real pain to build because the have some complicated meta-building process where the build code writes more code.  However, it is not too bad with the latest versions.  

1. We'll use cmake to set things up. [Download](http://www.cmake.org/cmake/resources/software.html) the zip distribution and add the bin folder inside to your msys path:
```bash
 export PATH=$PATH:/path/to/cmake/bin
```
2. Download the latest HDF5 source from [here](http://www.hdfgroup.org/HDF5/release/obtainsrc.html). 
3. Move into the src directory, make a build folder and move into it.  
3. Start the cmake gui with
```
cmake-gui ../
```
4. The GUI will fire up with the appropriate build and src directories.  Hit "Configure" to start things and choose MinGW MakeFiles with default native compilers. For some reason the first try flakes out because it doesn't find the C++ compiler so try again and it works. 
5. cmake doesn't pick up a necessary library so add -lws2_32 to both CMAKE_C_STANDARD_LIBRARIES and CMAKE_CXX_STANDARD_LIBRARIES. You can also choose a new install path with CMAKE_INSTALL_PREFIX. 
6. Also setup to build the shared and C++ libraries with HDF5_BUILD_CPP_LIB and BUILD_SHARED_LIB. 
7. Hit generate to create the makefiles and exit.
8. Build and install with
```bash
mingw-make install. 
```
### MinGW HDF5 Build Instructions

Prerequisites:
* The recent version of mingw-builds with gcc 4.7.1
* hdf5 1.8.9 source
* MSYS (get a complete bundle from here: http://sourceforge.net/apps/trac/mingw-w64/wiki/MSYS, rather than the MSYS website)
* cmake ( http://www.cmake.org/cmake/resources/software.html, I just used the standard zip and added the bin to my path). 

Build Instructions:
* Start with a MSYS bash shell.
* Untar the hdf5 source and move into the directory; mkdir build; and move into that. 
* Use your favourite editor to patch one of the cmake files: lines 569,571,582,584  of HDF5SOURCE/src/CMakeLists.txt change MSVC to MINGW. 
* You can use the cmake-gui tool but the command below should work.  Building FORTRAN failed for me but we don't use it anyways.
```bash 
cmake -C ../config/cmake/cacheinit.cmake -G"MSYS Makefiles" -DHDF5_BUILD_CPP_LIB:BOOL=ON -DHDF5_ENABLE_SZIP_SUPPORT:BOOL=OFF -DHDF5_ENABLE_Z_LIB_SUPPORT:BOOL=OFF -DHDF5_BUILD_FORTRAN:BOOL=OFF -DCMAKE_INSTALL_PREFIX:STRING=/home/qlab/hdf5 ..
```
* Build with:
```bash
cmake --build . --config Release
```
Run the checks if you want. Some of them take a long time but I only got three failures:
```bash
ctest . -C Release
make install
```

## OS X

OS X mostly works out of the box with the latest XCode installed. 
### HDF5 build instructions

Need to build HDF5 libraries with Clang in order to statically link to them. Download and unzip hdf5 source. Then run:
```bash
mkdir build
cd build
CC=clang CXX=clang++ CPPFLAGS='-stdlib=libc++' ../configure --prefix=/usr/local/hdf5 --enable-cxx
make
make install
```

## py2exe of Python APS GUI
This is straightforward with the included setup.py. 
```bash
cd QLABROOT/hardware/APS/python
python setup.py py2exe
```
This will generate a build and dist folder.  The dist folder is what we want but need to move in some dependencies that py2exe doesn't pick up. 
```bash
cd QLABROOT/hardware/APS/python/
cp APS.ui dist/
cp -r ../libaps-cpp/build32 dist/
cp -r ../bitfiles dist/
```
The folder can now be zipped and distributed. 

[1]: http://qt-project.org/wiki/PySide