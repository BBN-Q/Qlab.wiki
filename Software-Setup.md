# Requirements and Dependencies
## General

* Matlab >= 2011a

## libaps Driver

* Local builds of HDF5 dlls: hdf5.dll and hdf5_cpp.dll (OS X and Windows)
* libwinpthread-1.dll 
* libstdc++-6.dll
* LIBGCC_S_SJLJ-1.DLL 
* FTDI driver installed

# Building and Packaging Instructions
## HDF5
### MinGW HDF5 Build Instructions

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

 