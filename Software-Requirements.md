## General

* Matlab > 2011a

## libaps Driver

* MinGW builds of HDF5 dlls: hdf5.dll and hdf5_cpp.dll
* libwinpthread-1.dll 
* libstdc++-6.dll
* LIBGCC_S_SJLJ-1.DLL 
* FTDI driver installed

## MinGW HDF5 Build Instructions

## Mac HDF5 build instructions

Need to build HDF5 libraries with Clang in order to statically link to them. Download and unzip hdf5 source. Then run:
```bash
mkdir build
cd build
CC=clang CXX=clang++ CPPFLAGS='-stdlib=libc++' ../configure --prefix=/usr/local/hdf5 --enable-cxx
make
make install
```

## py2exe of Python APS GUI 