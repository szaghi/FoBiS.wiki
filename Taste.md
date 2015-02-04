Let us assume we have the following tree
```bash
└── src
    ├── cumbersome.f90
    └── nested-1
        ├── first_dep.f90
        └── nested-2
            └── second_dep.inc
```
This is just a cumbersome example... There are `use` hierarchy-dependency and `include` one. To correctly build such a project you must respect its own hierarchy of compilations. FoBiS.py can do it for you :-)

### Build all programs found

```bash
FoBiS.py build
```

FoBiS.py will recursively search for _program_ files in the directories nested in "./". Program files are captured by parsing each file found: a file is a _program-file_ if it contains the Fortran statement `program`.
It is worth noting that the above FoBiS.py call will use the default compilations options. Moreover, by default the parsed files have the following extensions:

+ modern standards:
    - *.f90*, *.F90*;
    - *.f95*, *.F95*;
    - *.f03*, *.F03*;
    - *.f08*, *.F08*;
    - *.f2k*, *.F2k*;
+ old standards:
    - *.f*, *.F*;
    - *.for*, *.FOR*;
    - *.fpp*, *.FPP*;
    - *.fortran*;
    - *.f77*, *.F77*;
+ included sources:
    - *.inc*, *.INC*;
    - *.h*, *.H*.

This list can be expanded adding custom included sources extensions. To this aim use the CLI option `-inc`
```bash
FoBiS.py build -inc .newF .oldF
```

For building our prototype example, FoBiS.py first include `second_dep.inc` where it is requested, then compile `first_dep.f90` and finally build the main program contained into `cumbersome.f90`. This is a general rule.

The default build directory is `./` thus our tree after the building process should be similar to the following
```bash
└── mod
└── obj
└── src
```
Two new directories, `mod` and `obj` are created: they contain the compiled objects and the module interfaces (if any). The path of these directory can be customized as well as the path of the build directory
```bash
FoBiS.py build -dobj my-objs -dmod my-mods -dbld my-build
```
It is worthy to note that the path of `obj` and `mod` directories are always relative the build one, thus with the above FoBiS.py invocation our tree will result in
```bash
└── my-build
    ├── my-mods
    └── my-objs
└── src
```

### Build all programs found excluding some files
Let us assume to add some sources into our tree, but we do not want to build them
```bash
└── src
    ├── bar.f
    ├── cumbersome.f90
    └── nested-1
        ├── first_dep.f90
        ├── foo.f90
        └── nested-2
            └── second_dep.inc
```
We want to exclude `foo.f90` and `bar.f`. We can just use the `-exclude` option
```bash
FoBiS.py build -exclude foo.f90 bar.f
```
FoBiS.py will recursively search for _program_ files in the directories nested in "./" and, excluding _foo.f90_ and _bar.f_, all other files will be parsed and, in case, built.

### Build a specific target
Let us assume to add another cumbersome program, namely `cumbersome2.f90`
```bash
└── src
    ├── cumbersome.f90
    └── nested-1
        ├── first_dep.f90
        └── nested-2
            ├── cumbersome2.f90
            └── second_dep.inc
```
We want to build on the last cumbersome program. We can just use the `-target` option

```bash
FoBiS.py build -target cumbersome2.f90
```
FoBiS.py will recursively search for `cumbersome2.f90` and for all its dependency files. Note that it is not strictly required for a target to be a program: it can by any compilable source. FoBiS.py will (re-)compile only the target file (no matter if it is a program-file or not) and all its dependencies if necessary. In case the target is a program the output name will be the `basename` without any extension (i.e. `cumbersome2` in the example). If a different output name is preferable it can be specified by the "-o" switch, namely
```bash
FoBiS.py build -target cumbersome2.f90 -o A-Custom-Output-Name
```

### Build a specific target with user-defined flags
The default compiling flags are minimal... `-c`! You can customize this flag with `-cflags` option
```bash
FoBiS.py build -cflags '-c -cpp -O2' -target cumbersome.f90
```
This is obviously valid also for the linking/preprocessing/libraries flags, namely `-lflags`, `-p` etc...

### Build large projects: maximize building speedup on parallel architectures
This is not the case, but building a huge project can be time consuming. Often, a source depends on many others that can be compiled concurrently. On parallel architectures FoBiS.py can build such a dependencies concurrently with a strong speedup on the serial compilation of each dependency. The concurrency compilation of independent sources is automatically handled by FoBiS.py you must only specify that you want take advantage of such a feature by the specification of the number of `cpus` must be used
```bash
FoBiS.py build -j #cpus
```

Using the switch "-j" enables a pool of concurrent jobs (the number of which should be equal to the number of physical cpus or cores available) for compiling targets dependencies. Presently, the pool is not optimized and balanced accordingly to the number of files that must be (re-)compiled.

### Including external libraries
The inclusion of external libraries is simply made by
```bash
FoBiS.py build -libs /strange_path_to/foo.a
```

### Build a library
Build a library involves some different steps with respect the building of a program. Consequently, FoBiS.py offers a rather *primitive* support for building libraries, both static and shared. Presently, this feature can be used only within `-target` switch: as a matter of fact, when building a library only its own compiled object should be linked, thus the target option is required. Notably, this should work only on Unix-like architectures. To build a library we must use the `-mklib` option
```bash
FoBiS.py build -target mylib.f90 -mklib static

FoBiS.py build -target mylib.f90 -mklib shared
```
Into _examples_ directory there is an example of a _cumbersome_ library building.

### Build a project pre-processing sources files with PreForM.py
FoBiS.py is well integrated with [PreForM.py](https://github.com/szaghi/PreForM), a powerful yet simple pre-processor mainly designed for Fortran poor-men. PreForM.py is template system (besides other things such as a `cpp-compatible` pre-processor) that is very helpful in many circumstances. Pre-process a project with PreForM.py and automatically build it with FoBiS.py is very simple, just activate the FoBiS.py CLI switch:
```bash
FoBiS.py build --preform
```
or
```bash
FoBiS.py build -pfm
```
Doing so, each source file is pre-processed by PreForM.py before it is compiled (note that the PreForM.py outputs are not stored: they are eliminated immediately after the compilation). Obviously, PreForM.py must be in your path. In some circumstances, we would like to store the PreForM.py outputs (for checking/debuggin or distributing them). To tell FoBiS.py to store these intermediate outputs just specify the path to store them with the `--pfm_dir` option
```bash
FoBiS.py build -pfm --pfm_dir my-pfmed-sources
```
It is worth noting that this path is relative the build path as the `obj` and `mod` directories. Moreover, someone would like to preprocess only a reduced set of sources instead of preprocessing all sources. This can be accomplished by specifying the preprocessed file extensions list with the option `--pfm_ext`
```bash
FoBiS.py build -pfm --pfm_dir my-pfmed-sources --pfm_ext .F90 .F95 .F03
```
With the above specification only the sources ending with `.F90`, `F95` and `.F03` are preprocessed with PreForM.py and save into `my-pdmed-sources`.

### Clean project tree
Clean project tree is simple as the build phase
```bash
FoBiS.py clean
```
The above command will simply remove the `obj` and `mod` directories. If in the build phase other paths have been used, they must be repeated for a correct clean, for example
```bash
FoBiS.py clean -dobj my-objs -dmod my-mods -dbld my-build
```
Moreover, the cleaning can be specialized for only the compiled objects and/or for only the target
```bash
FoBiS.py clean -only_obj

FoBiS.py clean -only_target
```

### Select the Compiler used
In all the above examples we have not specified which compiler FoBiS.py must use. By default FoBiS.py uses the Intel Fortran Compiler, in particular the serial compiler that has the command line name of `ifort`. The compiler can be selected by the `-compiler` option
```bash
FoBiS.py build -compiler GNU
```
Presently the supported compilers are:

* [X] Intel Fortran Compiler;
* [X] GNU gfortran;
* [X] g95;
* [ ] IBM XL Fortran Compiler;
* [ ] NAG Fortran Compiler;
* [ ] PGI Fortran Compiler;
* [X] custom.

The `custom` value selects a completely custom compiler for which the user must specify some other options.
#### Custom Compiler
When using a custom compiler you must also specify:

+ `-fc` the fortran compiler statement;
+ `-modsw`  the switch for setting the module searching path.

For example
```bash
FoBiS.py build -compiler custom -fc my_strange_compiler -modsw '-assume modules-path='
```
#### MPI Compiler
The compiler statement for MPI compilation is often different from the serial one. For the supported compilers the MPI statements can activated by the `-mpi` option
```bash
FoBiS.py build -compiler GNU -mpi

FoBiS.py build -mpi
```

### Fancy options
FoBiS.py has some other fancy options:

+ `build`:
    + `-colors` activate colors in shell prints [default: no colors];
    + `-l`/`--log` activate the creation of a log file [default: no log file];
    + `-q`/`--quiet` make FoBiS.py less verbose than default;
+ `clean`:
    + `-colors` activate colors in shell prints [default: no colors];
