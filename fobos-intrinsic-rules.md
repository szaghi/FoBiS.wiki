### Intrinsic rules

Besides the rules defined by the user into his fobos file, FoBiS.py has some *intrinsic*:

+ `-get`;
+ `-get_output_name`;
+ `-ford`;

#### get

This intrinsic rule can be used to get any options defined into the fobos file, e.g.

```bash
FoBiS.py rule -get build_dir
```
will get the definition (if any) of the output building directory. The actual fobos mode can also be specified, e.g.

```bash
FoBiS.py rule -mode static -get build_dir
```
The actual fobos file can also be specified, e.g.
```bash
FoBiS.py rule -f my_fobos -get build_dir
```

#### get_output_name

This intrinsic rule is useful for getting the actual output file name (of the specified target) that results by the options defined into the fobos file. As a matter of facts, the output name of the target depends on some options and it is not straightforward to infer it from fobos file. As an example, let us assume our fobos file is
```ini
[default]
...
build_dir = exes/
target = src/foo.f90
mklib = shared
...
```
Because the `output` option is not set, the output file name is built by means of the other options, i.e. `build_dir = exes/` means the file is placed into `exes/`, `target = src/foo.f90` means the base-name is `foo`, `mklib = shared` means the extension is `.so`, consequently
```bash
FoBiS.py rule -get_output_name
```
will produce `exes/foo.so`

#### ford

This intrinsic rule is not actually related to the fobos file (it can be executed even without a fobos file), but it is inserted into the `rule` execution mode because it performs a task not strictly related to the sources building. Indeed, it performs the building of the sources documentation by means of the [FORD](https://github.com/cmacmackin/ford) great tool. Its invocation needs the path to the main project documentation file (see ford documentation for more details)
```bash
FoBiS.py rule -ford path_to/main_doc_file.md
```
