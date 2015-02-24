### Interdependency between different project: auto-rebuild when an external project-dependency change

A helpful (thanks [Jacob](https://github.com/jacobwilliams) and [Tomas](https://github.com/Tobychev)) feature is to automatically (re-)compile your project when an external project, upon which the main project depends, changes.

This feature relies on the concept of `interdependent` projects. Let us assume we have 3 projects:

+ a first library project having its own fobos file;
+ a second library project having its own fobos file;
+ a program project that relies on the above libraries.

To correctly build the program project we must ensure that the libraries are update themselves. It is useful that when we build the program project the eventually necessity of the library re-building is automatically accomplished. This can be done setting a `dependon` option when building the program project
```bash
FoBiS.py build -target program.f90 -dependon ' ./path_to_library_1/fobos_lib:static ./path_to_library_2/fobos_lib:static' -o prog ...
```
The `dependon` option value has a simple syntax: it contains a list of dependencies definition that must contain the **relative** path to the fobos file of the dependency project and optionally the mode (*static* in the example) to be used (separated by `:` symbol). In case the mode is omitted the default (or the first) mode defined into the fobos file is used. The algorithm of the `dependon` building is simple

+ for each dependency:
    + FoBiS.py goes to the path where the dependency fobos is;
    + FoBiS.py is auto-executed as `FoBiS.py build -f fobos_file -mode selected_mode` (in the example `FoBiS.py build -f fobos_lib -mode static`);
+ FoBiS.py come back to the original directory and it continues to build the main project in the standard way.

In this way the building of the main program automatically handles the eventual necessity of the dependency library rebuilding. It is worth noting that the dependency project (the libraries in this example) **must** has its own fobos file. Secondly, the `dependon` option can be also defined into an eventual fobos file of the main program project, e.g.
```ini
[main-program]
cflags = ...
ext_lib = foo bar
dependon = ./relative_path_to_lib_foo/fobos:my_foo_mode ./relative_path_to_lib_bar/fobos:my_bar_mode
...
```
#### A note on the paths
It is worth noting that when `dependon` option is used some auxiliary paths are added to the main project. In particular the libraries search path and the include files search one are augmented by means of the dependencies build path and the dependencies modules ones, respectively. In the example above, due to the `dependon` option the auxiliary paths are added as follows

```python
dir_lib += ./path_to_lib_foo/foo_build/ ./path_to_lib_bar/bar_build/
dir_lib += ./path_to_lib_foo/foo_build/foo_mods/ ./path_to_lib_bar/bar_build/bar_mods/
```
where it has been assumed that the fobos of `foo` set
```ini
build_dir = foo_build
mod_dir = foo_mods
```
and the fobos of `bar` set
```ini
build_dir = bar_build
mod_dir = bar_mods
```

Note that there is an example into the examples directory.
