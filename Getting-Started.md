To start using FoBiS.py it is better to understand its Command Line Interface (CLI). Into your shell type
```bash
FoBiS.py -h
```
This will echo:
```bash
usage: FoBiS.py [-h] [-v] {rule,build,clean} ...

FoBiS.py, Fortran Building System for poor men

optional arguments:
  -h, --help          show this help message and exit
  -v, --version       Show version

Commands:
  Valid commands

  {rule,build,clean}
    build             Build all programs found or a specific target
    clean             Clean project: completely remove OBJ and MOD
                      directories... use carefully
    rule              Execute rules defined into a fobos file
```
There are 3 main commands

1. `build` for building your projects;
2. `clean` for cleaning previously built projects (use carefully);
3. `rule` for executing rules not strictly related to the building process, e.g. build documentation, creating project archive, etc.

Each command has its own options.

### Build

Printing the _build_ help message is simple
```bash
FoBiS.py build -h
```
This will echo
```bash
usage: FoBiS.py build [-h] [-f FOBOS] [-colors] [-l] [-q] [-j JOBS]
                      [-compiler COMPILER] [-fc FC] [-modsw MODSW] [-mpi]
                      [-cflags CFLAGS] [-lflags LFLAGS]
                      [-libs LIBS [LIBS ...]] [-i INCLUDE [INCLUDE ...]]
                      [-inc INC [INC ...]] [-p PREPROC] [-dobj OBJ_DIR]
                      [-dmod MOD_DIR] [-dbld BUILD_DIR] [-s SRC]
                      [-e EXCLUDE [EXCLUDE ...]] [-t TARGET] [-o OUTPUT]
                      [-mklib MKLIB] [-mode MODE] [-lmodes] [-m MAKEFILE_name]
                      [-pfm] [-dpfm PFM_DIR] [-epfm PFM_EXT [PFM_EXT ...]]

optional arguments:
  -h, --help            show this help message and exit
  -f FOBOS, --fobos FOBOS
                        Specify a "fobos" file named differently from "fobos"
  -colors               Activate colors in shell prints [default: no colors]
  -l, --log             Activate the creation of a log file [default: no log
                        file]
  -q, --quiet           Less verbose than default
  -j JOBS, --jobs JOBS  Specify the number of concurrent jobs used for
                        compiling dependencies [default 1]
  -compiler COMPILER    Compiler used: Intel, GNU, IBM, PGI, g95 or Custom
                        [default: Intel]
  -fc FC                Specify the Fortran compiler statement, necessary for
                        custom compiler specification (-compiler Custom)
  -modsw MODSW          Specify the switch for setting the module searching
                        path, necessary for custom compiler specification
                        (-compiler Custom)
  -mpi                  Use MPI enabled version of compiler
  -cflags CFLAGS        Compile flags
  -lflags LFLAGS        Link flags
  -libs LIBS [LIBS ...]
                        List of external libraries used
  -i INCLUDE [INCLUDE ...], --include INCLUDE [INCLUDE ...]
                        List of directories for searching included files
  -inc INC [INC ...]    List of custom-defined file extensions for include
                        files
  -p PREPROC, --preproc PREPROC
                        Preprocessor flags
  -dobj OBJ_DIR, --obj_dir OBJ_DIR
                        Directory containing compiled objects [default:
                        ./obj/]
  -dmod MOD_DIR, --mod_dir MOD_DIR
                        Directory containing .mod files of compiled objects
                        [default: ./mod/]
  -dbld BUILD_DIR, --build_dir BUILD_DIR
                        Directory containing executable objects [default: ./]
  -s SRC, --src SRC     Root-directory of source files [default: ./]
  -e EXCLUDE [EXCLUDE ...], --exclude EXCLUDE [EXCLUDE ...]
                        Exclude a list of files from the building process
  -t TARGET, --target TARGET
                        Specify a target file [default: all programs found]
  -o OUTPUT, --output OUTPUT
                        Specify the output file name is used with -target
                        switch [default: basename of target]
  -mklib MKLIB          Build library instead of program (use with -target
                        switch); usage: -mklib static or -mklib shared
  -mode MODE            Select a mode defined into a fobos file
  -lmodes               List the modes defined into a fobos file
  -m MAKEFILE_name, --makefile MAKEFILE_name
                        Generate a GNU Makefile for building the project
  -pfm, --preform       Use PreForM.py pre-processor for pre-processing
                        sources file
  -dpfm PFM_DIR, --pfm_dir PFM_DIR
                        Directory containing the sources processed with
                        PreForM.py [default: none, the processed files are
                        removed after used]
  -epfm PFM_EXT [PFM_EXT ...], --pfm_ext PFM_EXT [PFM_EXT ...]
                        List of custom-defined file extensions to be
                        preprocessed by PreForM.py [default: none, all files
                        are preprocessed if PreForM.py is used]
```
A lot of options! For the moment do not care about them, simply remember that FoBiS.py is highly customizable :-)

### Clean

Printing the _clean_ help message is simple
```bash
FoBiS.py clean -h
```
This will echo
```bash
usage: FoBiS.py clean [-h] [-f FOBOS] [-colors] [-dobj OBJ_DIR]
                      [-dmod MOD_DIR] [-dbld BUILD_DIR] [-t TARGET]
                      [-o OUTPUT] [-only_obj] [-only_target] [-mklib MKLIB]
                      [-mode MODE] [-lmodes]

optional arguments:
  -h, --help            show this help message and exit
  -f FOBOS, --fobos FOBOS
                        Specify a "fobos" file named differently from "fobos"
  -colors               Activate colors in shell prints [default: no colors]
  -dobj OBJ_DIR, --obj_dir OBJ_DIR
                        Directory containing compiled objects [default:
                        ./obj/]
  -dmod MOD_DIR, --mod_dir MOD_DIR
                        Directory containing .mod files of compiled objects
                        [default: ./mod/]
  -dbld BUILD_DIR, --build_dir BUILD_DIR
                        Directory containing executable objects [default: ./]
  -t TARGET, --target TARGET
                        Specify a target file [default: all programs found]
  -o OUTPUT, --output OUTPUT
                        Specify the output file name is used with -target
                        switch [default: basename of target]
  -only_obj             Clean only compiled objects and not also built targets
  -only_target          Clean only built targets and not also compiled objects
  -mklib MKLIB          Build library instead of program (use with -target
                        switch); usage: -mklib static or -mklib shared
  -mode MODE            Select a mode defined into a fobos file
  -lmodes               List the modes defined into a fobos file
```
Less options than *build*... but again just remember they exist!

### Rule

Printing the _rule_ help message is simple
```bash
FoBiS.py rule -h
```
This will echo
```bash
usage: FoBiS.py rule [-h] [-f FOBOS] [-ex RULE] [-ls] [-q]

optional arguments:
  -h, --help            show this help message and exit
  -f FOBOS, --fobos FOBOS
                        Specify a "fobos" file named differently from "fobos"
  -ex RULE, --execute RULE
                        Specify a rule (defined into fobos file) to be
                        executed
  -ls, --list           List the rules defined into a fobos file
  -q, --quiet           Less verbose than default
```
Very few options, they should be auto-explicative. However, it is worth noting that the *rule* command is the only that strictly requires a *fobos* file where the rules are defined. What is a *fobos* file is explained [[here|fobos]].

### FoBiS.py at work!

To learn FoBiS.py usage the fastest is to see it in action. In the following table there are examples ordered for increasing level of complexity

| Examples                                  |
|-------------------------------------------|
|[[A Taste of FoBiS.py|Taste]]              |
|[[fobos: the FoBiS.py makefile|fobos]]     |
|[[FoBiS.py in action|Projects-Using-FoBiS]]|
