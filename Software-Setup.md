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
## HDF5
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

### Mac HDF5 build instructions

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