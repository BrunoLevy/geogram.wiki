# Geogram compilation on Windows

Prerequisites
-------------
- git [here](https://git-scm.com/download/win) _use 64-bit Git for Windows Setup._
- Tortoise git [here](https://tortoisegit.org/) _optionnal, adds context menus to file browser, convenient_
- CMake [here](https://cmake.org/download/) _use cmake-xxxx-windows-x86_64.msi  IMPORTANT: select "Add CMake to system path for all users"_
- Visual C++ [here](https://visualstudio.microsoft.com/) _use community version_

Quick compilation guide
-----------------------
- git clone --recurse-submodules `https://github.com/BrunoLevy/geogram.git` _(if you installed Tortoise git, right click in current folder, git clone, enter repository address, select `recursive` checkbox)_
- open `Geogram` folder
- double click on `configure.bat` _it should display a message that solution was generated_ If it is not the case, see _Troubleshooting_ section below.
- open `Build/Windows/Geogram.sln` in VisualStudio
- set `Release` mode (default is `Debug`)
- build solution

This will compile the geogram library as well as demo programs. Demo
programs are generated in the `Build\Release\bin` subdirectory.

Additional information
----------------------
To get latest version of submodules, in a terminal 
  (or using `git shell here` if you installed Tortoise git):
```
   git submodule update --recursive --remote
```   

To compile additional [exploragram](https://github.com/BrunoLevy/exploragram) library:

clone "https://github.com/BrunoLevy/exploragram.git" in `geogram/src/lib/`, then reconfigure and make

Troubleshooting
---------------

- if nothing happens when you click on `configure.bat`, it may be because CMake was not added to the path.
- To figure out what happens, open a shell, `cd` to the directory where geogram is install and start
  `configure.bat` from there, then you will be able to see error messages if any.
