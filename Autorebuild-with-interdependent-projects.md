### Interdependency between different project: auto-rebuild when an external project-dependency change

A helpful (thanks [Jacob](https://github.com/jacobwilliams) and [Tomas](https://github.com/Tobychev)) feature is to automatically (re-)compile your project when an external project, upon which the main project depends, changes.

This feature relies on the concept of `interdependent` projects. Let us assume we have 2 projects:

+ a library project having its own fobos file;
+ a program project that relies on the above library.

To correctly build the program project we must ensure that the library is update itself. It is useful that when we build the program project the eventually necessity of the library re-building is automatically accomplished. This can be done setting a `dependon` option when building the program project
```bash
FoBiS.py build -target program.f90 -dependon ./path_to_library/fobos_lib:static -o prog ...
```
The `dependon` option value has a simple syntax: it must contain the **relative** path to the fobos file of the dependency project and optionally the mode (*static* in the example) to be used (separated by `:` symbol). In case the mode is omitted the default (or the first) mode defined into the fobos file is used. The algorithm of the `dependon` building is simple

+ FoBiS.py goes the path where the dependency fobos is;
+ FoBiS.py is auto-executed as `FoBiS.py build -f fobos_lib -mode static`;
+ FoBiS.py come back to the original directory and it continues to build the main project in the standard way.

In this way the building of the main program automatically handles the eventual necessity of the dependency library rebuilding. It is worth noting that the dependency project (the library in this example) **must** has its own fobos file. Secondly, the `dependon` option can be also defined into an eventual fobos file of the main program project, e.g.
```ini
[main-program]
cflags = ...
ext_lib = foo
dir_lib = ./path_to_lib_foo
dependon = ./relative_path_to_lib_foo/fobos:my_foo_mode
...
```

Note that, there is an example into the examples directory.
