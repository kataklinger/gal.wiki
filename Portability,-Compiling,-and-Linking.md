Portability, Compiling, and Linking
-----------------------------------

The Genetic Algorithm Library supports the following compilers and platforms:

|          | Microsoft C++  | Intel C++      | GCC G++         | Borland C++   | Sun Studio C++    |
|----------|----------------|----------------|-----------------|---------------|-------------------|
| Windows  | ✓<sup>12</sup> | ✓<sup>12</sup> | ✗               | ✓<sup>6</sup> | ✗                |
| Linux    | ✗              | ✓<sup>34</sup> | ✓<sup>34</sup>  | ✗            | ✗                 |
| Mac OS X | ✗              | ✓<sup>34</sup> | ✓<sup>34</sup>  | ✗            | ✗                 |
| *BSD     | ✗              | ✗             | ✓<sup>345</sup> | ✗            | ✗                 |
| Solaris  | ✗              | ✗             | ✓<sup>5</sup>    | ✗           | ✓<sup>7</sup>      |

|          |                                                           |
|----------|-----------------------------------------------------------|
| ✓        | - Compiler is supported.                                  |
| ✗        | - Compiler is not supported.                              |
| 1        | - Available as Visual Studio project.                     |
| 2        | - Can be compiled as static or dynamic library (DLL).     |
| 3        | - Makefile available.                                     |
| 4        | - Can only be compiled as static library.                 |
| 5        | - gmake command is used for building the library.         |
| 6        | - compiler must be configured to use the STLport library. |
| 7        | - dmake command is used for building the library.         |

The library contains a set of preprocessor directives that control the compilation process according to the detected compiler and the targeted operating system.

### Windows Platform

The Genetic Algorithm Library is available in two versions of Visual Studio 2005 projects. The first one is configured to use the Microsoft C/C++ compiler and the second one uses the Intel C++ compiler. Projects are located in _/vs_ directory.

To add the Genetic Algorithm Library functionality to the application, the library must be linked with it. There are two methods to do this in Visual Studio 2005:

*   Method 1
    
    Adding the Genetic Algorithm Library project to the application's solution, and then setting a reference to the Genetic Algorithm Library project.
    
*   Method 2
    1.  Adding _GeneticAlgorithm.lib_ to _Project Properties->Linker->Additional Dependencies_.
    2.  Setting the proper directories so that Visual Studio can find the library and its headers. This can be done locally or globally.
        1.  Locally
            *   Adding _GeneticLibrary.lib_ to:
                
                _Project Properties->Linker->General->Additional Library Directories_
                
            *   Adding the Genetic Algorithm Library source code directory (_/source_) to preprocessor searches:
                
                _Project Properties->C/C++->General->Additional Include Directories_
                
        2.  Globally by adding directories into the appropriate places (Include files and Library files)
            
            _Tools->Options->Projects and Solutions->VC++ Directories_
            

The procedures are same for both versions of the project.

The library can be compiled as a static or dynamic \[DLL\] library. It is compiled as a DLL, by default; if it is compiled and used as a static library, `GENETICLIBRARY_STATIC` must be defined.

Output files are _GeneticLibrary.dll_ and _GeneticLibrary.lib_ when the library is compiled as a DLL, or only _GeneticLibrary.lib_ if it is compiled as a static library. These files are located in the _/build/%configuration%/%compiler%_ directory, where _%configuration%_ is _debug_ or _release_, and _%compiler%_ is _msvc_ for the Microsoft C/C++ compiler, or _icc\_win_ for the Intel C++ compiler. The _GeneticLibrary.dll_ file must be copied to the same directory where the executable file of the application resides.

The Genetic Algorithm Library is linked against the dynamic version of the common run-time libraries \[CRT\], by default. When the library is linked against the dynamic version of the CRT, the application may fail to start on machines which do no have the Microsoft Visual C++ 2005 Redistributable Package installed. It is important to notice that the application which uses the Genetic Algorithm Library must be linked against the same version CRT as the library.

### Linux, Mac OS X, Solaris, and \*BSD Platforms

The compilation of the library can be done from the console by invoking _make_ with an appropriate Makefile. On the Solaris operating system, _gmake_ is used for compiling the library with GCC G++ and _dmake_ for compiling with Sun Studio C++. For \*BSD systems, use GNU make \[_gmake_\] instead of BSD make \[_make_\].

```
make -f %compiler%_%platform%_%configuration% all
```

where _%compiler%_ is:

*   _gcc_ - for GCC G++ compiler.
*   _icc_ - for Intel C++ compiler.
*   _scc_ - for Sun Studio C++ compiler.

_%platform%_s are the following:

*   _linux_ - for the Linux family of operating systems.
*   _macos_ - for the Mac OS X operating system.
*   _solaris_ - for the Solaris operating system.
*   _bsd_ - for the BSD family of operating systems.

and the configuration is one of these:

*   _debug_ - compiles the library with debugging information and no optimization.
*   _release_ - compiles the library with optimized code generation, and it strips the debugging information.

Makefiles are available in the _/makefiles_ directory.


```
make -f icc_linux_debug all
```
_Example: Compilation as Debug on Linux using Intel C++_

```
gmake -f gcc_bsd_release all
```
_Example - Compilation as Release on FreeBSD using GCC G++_

The output file is a static library named _libGeneticLibrary.a_ and it is located in the _/build/%configuration%/%compiler%\_%platform%_ directory.

To link the Genetic Algorithm Library with an application, the user must specify a path to the library and the name of the library file:

```
g++ -Wl,-L"%path_to_library%/build/%configuration%/%compiler%_%platform%"
     -lGeneticLibrary -o "application_executable" [list of object files]
```

For the Intel C++ compiler, the user should use the _icpc_ command instead of _g++_, and for the Sun Studio C++ compiler, the _cc_ command.

_%path\_to\_library%_ is the path to the directory where the library is located. On some platforms, there are additional requirements for linking the application with the Genetic Algorithm Library. On Linux, the _\-lrt_ switch must be specified to the linker. The Sun Studio linker requires the _\-library=stlport4_ and _\-lrt_ switches, and the GNU linker on \*BSD system requires the _\-march=i486_ and _\-lpthread_ switches.

### Portability

To port this library to other platforms with no major changes to the core of the library, the targeted platform must support:

*   Multithreading - if the targeted platform has POSIX Threads support, porting can be easier because the Genetic Algorithm Library already employs Pthreads for multithreading on UNIX-like systems.
*   Atomic increment, decrement operations as well as atomic compare and exchange instructions or atomic exchange operation.
*   STL - The Genetic Algorithm Library relies, in some segments, on STL and some nonstandard STL extensions such as `hash_map`.
*   IEEE754 standard for floating point numbers - some parts of the library, like the random number generator, assumes that the targeted processor architecture supports this standard.

