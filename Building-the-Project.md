# Building
You can build the project using [CMake](http://www.cmake.org/). CMake is a tool that generates cross-platform C/C++ projects, so you should be able to work with Visual Studio or Makefiles in theory, provided everything is set up correctly.

## Building on Windows
Unfortunately, we haven't been able to get a successful build on Windows yet. Because of this, it would probably be best to use a Linux virtual machine for development. We've made some progress in getting CMake to recognize wxWidgets, but getting CMake to recognize the other dependencies is a bit of a headache.

In order to get CMake to recognize wxWidgets you will need to download and install wxWidgets, then build it using the correct compiler for the IDE you want cmake to build the files for.  Instructions for how to do this with several compilers can be found in wxWidgets download under the docs folder in the "install" file.  Below are instructions for how to build wxWidgets for Visual Studio.

In order to do this for Visual Studio you will need to open a developer command prompt for your Visual Studio version. On my computer I found a shortcut in "C:\Program Files (x86)\Microsoft Visual Studio 12.0\Common7\Tools\Shortcuts". After opening the developer command prompt, navigate to %WXWIN%\build\msw.  Build the project using the command shown below.
```
 nmake /f makefile.vc  
```
This command will build wxWidgets in the default debug configuration as a static library.  Information about additional build configurations can be found in the install folder described above. 

CMake still can't accurately find Intel TBB on Windows.  However once you have it so CMake can find wxWidgets it will complete the project files. The project files from CMake will not compile because they are unable to find Intel TBB, however errors and other problems in the files can still be seen in Visual Studio.

## Building on Linux
Make sure you have CMake and all the necessary libraries (wxWidgets, TBB, etc.) installed. This can usually be done easily with your distribution's package manager, but you can install them manually otherwise. On Ubuntu/Mint/Debian/etc. this might translate to opening a terminal and entering:
```
sudo apt-get install g++ cmake libtbb-dev libwxgtk3.0-dev freeglut3-dev libglew-dev libglm-dev
```
These dependencies may change as the project progresses.

(EDIT: if you try to install with wxWidgets 2.8--rather than 3.0--the project may not compile)


Next, download the repository and cd into the project root directory. For example, if you just need to build the project without making any changes to it,
```
git clone https://github.com/ksundberg/CS5500.git
cd CS5500
```
(Note: if you want to change the code to make a pull request, you'll need to fork the repo before cloning it. [Further reading](https://help.github.com/articles/fork-a-repo/))  

Now, we can use CMake to generate a Makefile for us. CMake requires both,
* **A source directory**: the project root where CMakeLists.txt lives
* **A build directory**: where to generate a Makefile to compile the project in this case. 

The canonical way to do this is to create a build directory in the project, and run `cmake` on the project root.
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