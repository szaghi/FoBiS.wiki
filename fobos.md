## <a name="fobos"></a>fobos: the FoBiS.py makefile
For dealing with (repetitive) buildings of complex projects, FoBiS.py execution can be driven by means of a configuration file placed into the current working directory and named _fobos_, FOrtran Building OptionS file. The options defined into _fobos_ file override or in the case of _cflags_, _lflags_ and _preproc_ overload, the CLI arguments: this file is designed to act as a makefile, but with a very simple syntax (similar to INI files). _fobos_ file has exactly the same options available for the command line, in particular the options names are identical to the extended switches names (the ones prefixed with '--') or to the abbreviated ones (prefixed with '-') in case they are the only defined. If an option is present it will overrides the default value of CLI. Options can be commented with "#" symbol.

Note that if the fobos file is placed into the current working directory it is automatically loaded for both _build_ and _clean_ executions of FoBiS.py, however if a _fobos_ file is placed elsewhere and/or it is named differently from _fobos_ it can still be specified by means of "-f" switch
```bash
FoBiS.py build -f /other_path/fobos.other_name

FoBiS.py clean -f /other_path/fobos.other_name
```
Using this feature it is simple to perform context-specific buildings accordingly to different goals, e.g. it is convenient to have concurrently more _fobos_ files, one for debug building, one for release building, one for AIX architecture, one for MPI building and so on. Nevertheless, many programmers prefer to have only one "makefile" into which different building profiles (hereafter defined _modes_) are defined (they being selected by means of defined switches). For this reason two different kind of fobos file can be defined accordingly to the user _modus operandi_:
+ a fobos file with only one default building _mode_;
+ a fobos file with many different building _modes_.

In the following the two kind of fobos files are described. Note that the fobos file can be used also to define _rules_ for performing minor-tasks, see the [rules](#fobos-rules) section.

### <a name="single-mode-fobos"></a>single-building-mode fobos file
This kind of fobos file _should_ have only one building mode defined by the section _[default]_, e.g.
```ini
[default]
help      = This is the help message...
colors    = True
quiet     = False
jobs      = 1
compiler  = custom
fc        = ifort
modsw     = -module
mpi       = False
cflags    = -c -cpp -O2
lflags    = -O2
preproc   = -DPROFILING
libs      = lib/bar.so lib/boo.a
include   = other_include_path another_include_path
inc       = .cmn .icp
mod_dir   = ./mod/
obj_dir   = ./obj/
build_dir = ./
src       = ./src/
exclude   = pon.F cin.f90
mklib     = static
log       = False
target    = foo.f90
output    = FoO
```
Note that due to the design-idea of this kind of fobos file, only one default mode should be defined, but if other modes (sections) are defined, only the one named _default_ is used, whereas the others are ignored. Moreover, the default mode can be placed everywhere into the file, it is not requested to be the first mode defined. Finally, if there is no section named default an error message is prompted, e.g.
```bash
Error: fobos file has not "modes" section neither "default" one
```
The fobos files of the provided [examples](#examples) show rules usage.

### <a name="many-mode-fobos"></a>many-building-modes fobos file
This kind of fobos file can have many different building modes, as a consequence it is necessary a mechanism (a switch) to select one mode (in the following indicated as mode) respect to the others. Such a switch mechanism is defined by a particular section defined into the fobos file, namely the section _modes_, that has only one option named again _modes_, which lists the available modes defined into the fobos file, e.g.
```ini
[modes]
modes = debug-gnu realese-gnu dbg-intel

[debug-gnu]
help     = Compile with GNU gfortran in debug mode
compiler = gnu
cflags   = -c -cpp -O0 -C -g
...

[realese-gnu]
help     = Compile with GNU gfortran in realese mode
compiler = gnu
cflags   = -c -cpp -O3
...

[dbg-intel]
help     = Compile with Intel Fortran in debug mode
compiler = intel
cflags   = -c -cpp -O0 -debug all -warn all
...

```
The presence of the section and option _modes_ distinguishes a single-building-mode fobos file from a many-building-modes one, as consequence this section should be the first defined into the fobos file. However, it is possible to place the sections in any order, even with the _modes_ one placed at the end of the fobos file. When a many-building-modes fobos file is used, the switch _-mode_ must be used when invoking FoBiS.py for selecting a particular mode, e.g.

```bash
FoBiS.py build -mode realese-gnu
```
or, if the fobos file has user-defined name
```bash
FoBiS.py build -f fobos.other.name -mode realese-gnu
```
In the case the switch _-mode_ is omitted, the first defined mode is used (in the example above it is the mode _debug-gnu_). It is worth noting that if the switch _-mode_ is used with a mode name not present in the list defined into the fobos file, an error message is prompted, e.g.
```bash
FoBiS.py build -mode unknown-mode

Error: the mode "unknown-mode" is not defined into the fobos file. Defined modes are:
  - "debug-gnu" Compile with GNU gfortran in debug mode
  - "realese-gnu" Compile with GNU gfortran in realese mode
  - "dbg-intel" Compile with Intel Fortran in debug mode
```
There is also a CLI switch, for both _clean_ and _build_ excutions, for listing the modes defined into a fobos file
```bash
FoBiS.py build -lmodes
```
or
```bash
FoBiS.py clean -lmodes
```
than a list of modes is prompted, e.g.
```bash
FoBiS.py build -lmodes

The fobos file defines the following modes:
  - "debug-gnu" Compile with GNU gfortran in debug mode
  - "realese-gnu" Compile with GNU gfortran in realese mode
  - "dbg-intel" Compile with Intel Fortran in debug mode
```
The fobos files of the provided [examples](#examples) show rules usage.

### <a name="fobos-rules"></a>Rules: using fobos file for performing minor (repetitive) tasks
Among the others, one useful feature of GNU Make is the ability to perform heterogeneous tasks other than the code building. In general, a _makefile_ can contain generic _rules_ designed to perform any kind of tasks (not only to compile and link codes), e.g. it is often useful to define rule for creating documentation or to generate an archive containing the whole project, just to cite the two most common minor-tasks performed. The fobos file has a similar feature.

For both single and many building-modes fobos file, it is possible to define as many _rules_ as you want by means of a special set of fobos sections. The name of such a section _must_ start with the prefix _rule-_ and can have many defined options named with the starting prefix _rule_ containing the commands that must be executed. For example
```ini
...
[rule-makedoc]
help = Rule for building documentation from source files
rule = doxygen doxy.config
...
[rule-maketar]
quiet   = True
help    = Rule for building project archive
rule_rm = rm -f project.tar
rule_mk = tar cf project.tar *
...
```
this defines two (auto explicative) rules. Note that three different options can be defined: _help_ contains the help message describing the aim of the rule, _quiet_ makes less verbose the output of rules execution and list (suppressing the commands printing, it overrides the -q switch of CLI) and _rule_ that actually defines the rule's commands. Note also that if more than one options have the same name, only the last command is executed. In order to use the defined rules, FoBiS.py must be invoked by means of _rule_ execution: the rules are not usable in the _build_ and _clean_ executions switches. The _rule_ execution has the following CLI:
```bash
FoBiS.py rule -h
```
This will echo:
```bash
usage: FoBiS.py rule [-h] [-f FOBOS] [-ex RULE] [-ls]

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
Assuming to have defined the 2 rules of the example above, to list the defined rules type
```bash
FoBiS.py rule --list
```
This will echo:
```bash
The fobos file defines the following rules:
 - "makedoc" Rule for building the documentation from source files
       Command => doxygen doxy.config
  - "maketar" Rule for building project archive
```
To execute one rule type
```bash
FoBiS.py rule --execute makedoc
```
Note that if a typo is made when selecting the rule, an error message is prompted
```bash
FoBiS.py rule --execute makedocs
```
This will echo:
```bash
Error: the rule "makedocs" is not defined into the fobos file. Defined rules are:
  - "makedoc" Rule for building the documentation from source files
       Command => doxygen doxy.config
  - "maketar" Rule for building project archive
```
The fobos files of the provided [examples](#examples) show rules usage.

Go to [Top](#top) or [Toc](#toc)
## <a name="makefile"></a>fobos: Generating a GNU Makefile for building the project
If you absolutely need to work with GNU Make, FoBiS.py can still help you. It is possible to generate a valid GNU makefile in a fully automatic way by means of the _-m_ or _-makefile_ switch of the build execution:
```bash
FoBiS.py build -m my-makefile
```
Using the switch _-m_ the project is not actually built, instead the file _my-makefile_ is created with valid instructions for building the project by means of GNU Make. It is worth noting that this building mode can be coupled with _fobos_ file acting as a _translator_ from the very simple and friendly _fobos_ syntax to the very cumbersome one of GNU Make:
```bash
FoBiS.py build -m my-makefile -f my-fobos
```
Note that the makefiles generated by FoBiS.py have some auxiliary rules for minor tasks, e.g. clean the project, build the directories, etc.

Finally, for brave users only, it is possible to write a rule into _fobos_ for generating the makefile like the following:
```ini
...
[rule-genmakefile]
help = A crazy rule for generating a makefile from fobos by means of FoBiS.py
rule = FoBiS.py build -m makefile
```
Typing
```bash
FoBiS.py rule -ex genmakefile
```
the file _makefile_ will contain the GNU Make instructions for building the project exactly as _fobos_ does.

Go to [Top](#top) or [Toc](#toc)
## <a name="examples"></a>Examples
Into the directory _examples_ there are some KISS examples, just read their provided _REAMDE.md_. Here is reported only the fobos file of the "cumbersome_dependency_program" example where the main features of fobos file are shown.

#### Example of features-rich fobos file
```ini
[modes]
modes = gnu custom

[gnu]
help      = Mode "gnu" use GNU gfortran for building the project within PreForM.py pre-processor
compiler  = Gnu
mpi       = False
cflags    = -c
mod_dir   = ./mod/
obj_dir   = ./obj/
build_dir = ./build/
src       = ./src/
colors    = True
quiet     = False
jobs      = 1
inc       = .h .H
target    = cumbersome.f90
output    = Cumbersome
log       = True
preform   = True

[custom]
help      = Mode "custom" use g95 for building the project
compiler  = custom
fc        = g95
modsw     = -fmod=
mpi       = False
cflags    = -c
mod_dir   = ./mod/
obj_dir   = ./obj/
build_dir = ./build/
src       = ./src/
colors    = True
quiet     = False
jobs      = 1
inc       = .h .H
target    = cumbersome.f90
output    = Cumbersome
log       = True

[rule-makedoc]
help  = Rule for building the documentation
quiet = True
rule  = echo "I am making the doc... nope, this is a joke!"

[rule-maketar]
help = Rule for creating a projet tar archive
rule = tar cf cum_example.tar *
```

Go to [Top](#top) or [Toc](#toc)
## <a name="tips"></a>Tips for non pythonic users
In the examples above FoBiS.py is supposed to have the executable permissions, thus it is used without an explicit invocation of the Python interpreter. In general, if FoBiS.py is not set to have executable permissions, it must be executed as:

```bash
python FoBiS.py ...
```
Go to [Top](#top) or [Toc](#toc)
## <a name="versions"></a>Version History
In the following the changelog of most important releases is reported.
### v1.2.4
##### Download [ZIP](https://github.com/szaghi/FoBiS/archive/v1.2.4.zip) ball or [TAR](https://github.com/szaghi/FoBiS/archive/v1.2.4.tar.gz) one
Integrate with [PreForM.py](https://github.com/szaghi/PreForM) pre-processor. Fully backward compatible.
### v1.1.4
##### Download [ZIP](https://github.com/szaghi/FoBiS/archive/v1.1.4.zip) ball or [TAR](https://github.com/szaghi/FoBiS/archive/v1.1.4.tar.gz) one
Add support for both Python 2.7+ and Python 3.x. Fully backward compatible.
### v1.1.3
##### Download [ZIP](https://github.com/szaghi/FoBiS/archive/v1.1.3.zip) ball or [TAR](https://github.com/szaghi/FoBiS/archive/v1.1.3.tar.gz) one
Implement GNU Make makefile generation. Fully backward compatible.
### v1.0.3
##### Download [ZIP](https://github.com/szaghi/FoBiS/archive/v1.0.3.zip) ball or [TAR](https://github.com/szaghi/FoBiS/archive/v1.0.3.tar.gz) one
First stable release.

Go to [Top](#top) or [Toc](#toc)
