# Geogram compilation on MacOS

Prerequisites
-------------
- CMake
- C++ compiler (clang)

Quick compilation guide
-----------------------
```
$ git clone --recurse-submodules https://github.com/BrunoLevy/geogram.git
$ cd geogram
$ git submodule update --recursive --remote 
$ ./configure.sh
$ cd Build/Darwin-clang-dynamic-Release
$ make -j 8
```

This will compile the geogram library as well as demo programs. Demo
programs are generated in the `bin/` subdirectory.

*Note:* The third command (`git submodule update ...`) is optional. It gets
the latest version of the submodules.


