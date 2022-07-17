# Geogram compilation on Linux

Prerequisites
-------------
- CMake
- g++ compiler
- X11 development libraries

On a Debian system, dependancies can be installed as follows:
```
$ sudo apt-get install cmake build-essential libX11-dev libxcb1-dev libxau-dev libxdmcp-dev 
```

Quick compilation guide
-----------------------
```
$ git clone --recurse-submodules https://github.com/BrunoLevy/geogram.git
$ cd geogram
$ git submodule update --recursive --remote
$ ./configure.sh
$ cd Build/Linux64-gcc-dynamic-Release
$ make -j 8
```

This will compile the geogram library as well as demo programs. Demo
programs are generated in the `bin/` subdirectory.

*Note:* The third command (`git submodule update ...`) is optional. It gets
the latest version of the submodules.
