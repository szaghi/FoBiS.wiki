## fobos: the FoBiS.py makefile
For dealing with (repetitive) buildings of complex projects, FoBiS.py execution can be driven by means of a configuration file placed into the current working directory and named _fobos_, `FOrtran Building OptionS` file.

The options defined into _fobos_ file override or in the case of _cflags_, _lflags_ and _preproc_ overload, the CLI arguments.

##### fobos file is designed to act as a makefile, but with a very simple syntax (similar to INI files): its brevity is a design parameter!

_fobos_ file has exactly the same options available for the command line, in particular the options names are identical to the extended switches names (the ones prefixed with `--`) or to the abbreviated ones (prefixed with `-`) in case they are the only defined. If an option is present it will overrides the default value of CLI. Options can be commented with "#" symbol.

Note that if the fobos file is placed into the current working directory it is automatically loaded for both _build_ and _clean_ executions of FoBiS.py, however if a _fobos_ file is placed elsewhere and/or it is named differently from _fobos_ it can still be specified by means of `-f` switch
```bash
FoBiS.py build -f /other_path/fobos.other_name

FoBiS.py clean -f /other_path/fobos.other_name
```
Using this feature it is simple to perform context-specific buildings accordingly to different goals, e.g. it is convenient to have concurrently more _fobos_ files, one for debug building, one for release building, one for AIX architecture, one for MPI building and so on. Nevertheless, many programmers prefer to have only one "makefile" into which different building profiles (hereafter defined _modes_) are defined (they being selected by means of defined switches). For this reason two different kind of fobos file can be defined accordingly to the user _modus operandi_:
+ a fobos file with only one default building _mode_;
+ a fobos file with many different building _modes_.

For more details read:

+ [[fobos-single-building-mode]]
+ [[fobos-many-building-modes]]
+ [[fobos-modes-templates]]
+ [[fobos-modes-variables]]
+ [[fobos-rules]]
+ [[fobos-examples]]
+ [[Generating-GNU-makefile]]
