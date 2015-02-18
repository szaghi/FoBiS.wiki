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
usage: FoBiS.py build [-h] [-compiler {gnu,intel,g95,custom}] [-fc FC]
                      [-cflags CFLAGS] [-lflags LFLAGS] [-p PREPROC]
                      [-modsw MODSW] [-mpi] [-mklib {static,shared}] [-ch]
                      [-s SRC] [-dbld BUILD_DIR] [-dobj OBJ_DIR]
                      [-dmod MOD_DIR] [-dlib LIB_DIR [LIB_DIR ...]]
                      [-i INCLUDE [INCLUDE ...]] [-t TARGET] [-o OUTPUT]
                      [-e EXCLUDE [EXCLUDE ...]] [-inc INC [INC ...]]
                      [-libs LIBS [LIBS ...]] [-vlibs VLIBS [VLIBS ...]]
                      [-ext_libs EXT_LIBS [EXT_LIBS ...]]
                      [-ext_vlibs EXT_VLIBS [EXT_VLIBS ...]] [-f FOBOS] [-fci]
                      [-mode MODE] [-lmodes] [-pfm] [-dpfm PFM_DIR]
                      [-epfm PFM_EXT [PFM_EXT ...]] [-colors] [-l] [-q]
                      [-j JOBS] [-m MAKEFILE_name]

optional arguments:
  -h, --help            show this help message and exit

compiler:
  -compiler {gnu,intel,g95,custom}
                        Compiler used (value is case insensitive, default
                        intel)
  -fc FC                Specify the Fortran compiler statement, necessary for
                        custom compiler specification (-compiler Custom)
  -cflags CFLAGS        Compile flags
  -lflags LFLAGS        Link flags
  -p PREPROC, --preproc PREPROC
                        Preprocessor flags
  -modsw MODSW          Specify the switch for setting the module searching
                        path, necessary for custom compiler specification
                        (-compiler Custom)
  -mpi                  Use MPI enabled version of compiler
  -mklib {static,shared}
                        Build library instead of program (use with -target
                        switch)
  -ch, --cflags_heritage
                        Store cflags as a heritage for the next build: if
                        cflags change re-compile all

directories:
  -s SRC, --src SRC     Root-directory of source files [default: ./]
  -dbld BUILD_DIR, --build_dir BUILD_DIR
                        Directory containing executable objects [default: ./]
  -dobj OBJ_DIR, --obj_dir OBJ_DIR
                        Directory containing compiled objects [default:
                        ./obj/]
  -dmod MOD_DIR, --mod_dir MOD_DIR
                        Directory containing .mod files of compiled objects
                        [default: ./mod/]
  -dlib LIB_DIR [LIB_DIR ...], --lib_dir LIB_DIR [LIB_DIR ...]
                        List of directories searched for libraries [default:
                        None]
  -i INCLUDE [INCLUDE ...], --include INCLUDE [INCLUDE ...]
                        List of directories for searching included files

files:
  -t TARGET, --target TARGET
                        Specify a target file [default: all programs found]
  -o OUTPUT, --output OUTPUT
                        Specify the output file name is used with -target
                        switch [default: basename of target]
  -e EXCLUDE [EXCLUDE ...], --exclude EXCLUDE [EXCLUDE ...]
                        Exclude a list of files from the building process
  -inc INC [INC ...]    List of custom-defined file extensions for include
                        files
  -libs LIBS [LIBS ...]
                        List of external libraries used that are not into the
                        path: specify with full paths [default: None]
  -vlibs VLIBS [VLIBS ...]
                        List of external libraries used that are not into the
                        path and that are volatile (can change thus triggering
                        re-building): specify with full paths [default: None]
  -ext_libs EXT_LIBS [EXT_LIBS ...]
                        List of external libraries used that are into compiler
                        path [default: None]
  -ext_vlibs EXT_VLIBS [EXT_VLIBS ...]
                        List of external libraries used that are into compiler
                        path and that are volatile (can change thus triggering
                        re-building) [default: None]

fobos:
  -f FOBOS, --fobos FOBOS
                        Specify a "fobos" file named differently from "fobos"
  -fci, --fobos_case_insensitive
                        Assume fobos inputs as case insensitive [defaul:
                        False, case sensitive]
  -mode MODE            Select a mode defined into a fobos file
  -lmodes               List the modes defined into a fobos file

PreForM.py:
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

fancy:
  -colors               Activate colors in shell prints [default: no colors]
  -l, --log             Activate the creation of a log file [default: no log
                        file]
  -q, --quiet           Less verbose than default
  -j JOBS, --jobs JOBS  Specify the number of concurrent jobs used for
                        compiling dependencies [default 1]
  -m MAKEFILE_name, --makefile MAKEFILE_name
                        Generate a GNU Makefile for building the project
```
A lot of options! For the moment do not care about them, simply remember that FoBiS.py is highly customizable :-)

### Clean

Printing the _clean_ help message is simple
```bash
FoBiS.py clean -h
```
This will echo
```bash
usage: FoBiS.py clean [-h] [-only_obj] [-only_target] [-mklib MKLIB]
                      [-dobj OBJ_DIR] [-dmod MOD_DIR] [-dbld BUILD_DIR]
                      [-t TARGET] [-o OUTPUT] [-f FOBOS] [-fci] [-mode MODE]
                      [-lmodes] [-colors]

optional arguments:
  -h, --help            show this help message and exit

compiler:
  -only_obj             Clean only compiled objects and not also built targets
  -only_target          Clean only built targets and not also compiled objects
  -mklib MKLIB          Build library instead of program (use with -target
                        switch); usage: -mklib static or -mklib shared

directories:
  -dobj OBJ_DIR, --obj_dir OBJ_DIR
                        Directory containing compiled objects [default:
                        ./obj/]
  -dmod MOD_DIR, --mod_dir MOD_DIR
                        Directory containing .mod files of compiled objects
                        [default: ./mod/]
  -dbld BUILD_DIR, --build_dir BUILD_DIR
                        Directory containing executable objects [default: ./]

files:
  -t TARGET, --target TARGET
                        Specify a target file [default: all programs found]
  -o OUTPUT, --output OUTPUT
                        Specify the output file name is used with -target
                        switch [default: basename of target]

fobos:
  -f FOBOS, --fobos FOBOS
                        Specify a "fobos" file named differently from "fobos"
  -fci, --fobos_case_insensitive
                        Assume fobos inputs as case insensitive [defaul:
                        False, case sensitive]
  -mode MODE            Select a mode defined into a fobos file
  -lmodes               List the modes defined into a fobos file

fancy:
  -colors               Activate colors in shell prints [default: no colors]
```
Less options than *build*... but again just remember they exist!

### Rule

Printing the _rule_ help message is simple
```bash
FoBiS.py rule -h
```
This will echo
```bash
usage: FoBiS.py rule [-h] [-f FOBOS] [-fci] [-ex RULE] [-ls] [-q]

optional arguments:
  -h, --help            show this help message and exit
  -f FOBOS, --fobos FOBOS
                        Specify a "fobos" file named differently from "fobos"
  -fci, --fobos_case_insensitive
                        Assume fobos inputs as case insensitive [defaul:
                        False, case sensitive]
  -ex RULE, --execute RULE
                        Specify a rule (defined into fobos file) to be
                        executed
  -ls, --list           List the rules defined into a fobos file
  -q, --quiet           Less verbose than default
```
Very few options, they should be auto-explicative. However, it is worth noting that the *rule* command is the only that strictly requires a *fobos* file where the rules are defined. What is a *fobos* file is explained [[here|fobos]].

### A note on quoted string arguments
FoBiS.py relies for its CLI on the great module `argparse`. However, `argparse` has known [bug]() with arguments passed as *quoted strings*. For example, it is very common to pass compile and link flags as quoted strings
```bash
FoBiS.py build -cflags "-c -fPIC" -lflags "-shared"...
```
This can make `argparse` *confused* and failing in recognizing the arguments. To avoid such a bad circumstance, simply prefix the string a white space
```bash
FoBiS.py build -cflags " -c -fPIC" -lflags " -shared"...
```

### FoBiS.py at work!

To learn FoBiS.py usage the fastest is to see it in action. In the following table there are examples ordered for increasing level of complexity

| Examples                                  |
|-------------------------------------------|
|[[A Taste of FoBiS.py|Taste]]              |
|[[fobos: the FoBiS.py makefile|fobos]]     |
|[[FoBiS.py in action|Projects-Using-FoBiS]]|
