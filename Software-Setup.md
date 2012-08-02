# Requirements and Dependencies
## General

* Matlab >= 2011a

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
    cmake -C ../config/cmake/cacheinit.cmake -G"MSYS Makefiles" -DHDF5_BUILD_CPP_LIB:BOOL=ON -DHDF5_ENABLE_SZIP_SUPPORT:BOOL=OFF -DHDF5_ENABLE_Z_LIB_SUPPORT:BOOL=OFF -DHDF5_BUILD_FORTRAN:BOOL=OFF -DCMAKE_INSTALL_PREFIX:STRING=/home/qlab/hdf5 ..
    Build with:
    cmake --build . --config Release
    Run the checks if you want. Some of them take a long time but I only got three failures:
    ctest . -C Release
    Install with:
    make install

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

 