# Building
You can build the project using [CMake](http://www.cmake.org/). CMake is a tool that generates cross-platform C/C++ projects, so you should be able to work with Visual Studio or Makefiles, provided everything is set up correctly.

## Building on Windows
Currently, CMake can't accurately find wxWidgets or Intel TBB when they're installed on Windows. This causes CMake to fail when generating a Visual Studio project. Until this is resolved, you may need to use a Linux virtual machine to build the project.

## Building on Linux
Make sure you have CMake and all the necessary libraries (wxWidgets, TBB, etc.) installed. This can usually be done easily with your distribution's package manager, but you can install them manually otherwise. On Ubuntu/Mint/Debian/etc. this might translate to opening a terminal and entering:
```
sudo apt-get install libtbb-dev libwxgtk3.0-dev libwxgtk3.0-dbg
```
(EDIT: if you try to install with wxWidgets 2.8--rather than 3.0--the project may not compile)


Next, download the repository and cd into the project root directory. For example, if you just need to build the project without making any changes to it,
```
git clone https://github.com/ksundberg/CS5500.git
cd CS5500
```
(Note: if you want to change the code to make a pull request, you'll need to fork the repo before cloning it. [Further reading](https://help.github.com/articles/fork-a-repo/))  

Now, we can use CMake to generate a Makefile for us. CMake requires both a source directory--the project root where CMakeLists.txt lives--and a build directory--where to generate a Makefile in this case. The canonical way to do this is to create a build directory in the project, and run `cmake` on the project root.
```
mkdir build
cd build
cmake ..
```
By default, CMake will create a Makefile in the directory it was run in. You should be able to compile the project now.
```
make
```
If all goes well, `make` will leave two executables in your build directory. `torus` and `torus_test`, at least until we come up with a better name.
```
./torus # Runs the program.
./torus_test # Runs all the tests.
```

### Creating an Eclipse Project
If typing `make` into a terminal and reading through a bunch of chicken-scrawled compiler errors isn't your thing, CMake can generate projects for various IDEs. To create an Eclipse CDT project, for example, you'll need to have your build directory sit outside the project directory.
```
# Currently in the CS5500 project root.
mkdir ../build
cd ../build
cmake -G"Eclipse CDT4 - Unix Makefiles" -D CMAKE_BUILD_TYPE=Debug ../CS5500
```
([Further reading for this example.](http://www.cmake.org/Wiki/Eclipse_CDT4_Generator))

CMake can also specify source and build directories with its built-in GUI application.