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

#### Gcov analyzer

This intrinsic rule parses (by means of a parser builtin into FoBiS.py) all `.gcov` files found into the root directory where FoBiS.py is executed and produces a pretty markdown file (for each `.gcov` file) containing a curated report of the coverage analysis. Obviously, the `gcov` tool must be executed before running this intrinsic rule. Let us consider an example. The tree of our example looks like
```bash
src
├── cumbersome.f90
└── nested-1
    ├── first_dep.f90
    └── nested-2
        └── second_dep.inc
```
In order to obtain the coverage reports we must follow the steps below

##### Compile with coverage enabling flags

The project must be compiled with the coverage flags:
```bash
FoBiS.py build -compiler gnu -coverage --target src/cumbersome.f90 -o cumbersome
```
This instruments the code with coverage tools for analysing the sources.

##### Run the instrumented code
The instrumented code must be run in order to collect coverage data.
```bash
./cumbersome
```

##### Run gcov tool
Running the `gcov` tool will produce the `.gcov` files
```bash
gcov -o obj/ src/cumbersome.f90 src/nested-1/first_dep.f90
```
This generates two files into the root directory:
+ `cumbersome.f90.gcov`
+ `first_dep.f90.gcov`
You can place these files everywhere into the root directory.

##### Run FoBiS.py analyzer
The produced `.gcov` files are not simple to read, thus a pretty-printed report can be very useful. FoBiS.py has its own analyzer able to generate a pretty-printed report in markdown format.
The syntax of this intrinsic rule is the following:
```bash
FoBiS.py rule -gcov_analyzer GCOV_REPORTS_DIR [REPORT_SUMMARY_FILE_NAME]
```
the `GCOV_REPORTS_DIR` is required and indicates the directory where the reports are placed. The `REPORT_SUMMARY_FILE_NAME` is optional and indicated the title and also the file name (without extension and without path) of summary file containing a summary of all the analyzed files. In the present example we can run

```bash
FoBiS.py rule -gcov_analyzer coverage-reports/ Coverage-Analysis
```
The generated files are:

+ `coverage-reports/Coverage-Analysis.md`
+ `coverage-reports/cumbersome.f90.gcov-report.md`
+ `coverage-reports/first_dep.f90.gcov-report.md`

An example of a FoBiS.py summary report can be seen [here](https://github.com/szaghi/BeFoR64/wiki/Coverage-Analysis) and a report of single file [here](https://github.com/szaghi/BeFoR64/wiki/Lib_Base64.f90.gcov).

All the above steps can be conveniently packed into a standard fobos rule defined inside a fobos file:
```ini
[rule-coverage-analysis]
help   = Perform coverage analysis
rule_1 = FoBiS.py build -compiler gnu -coverage --target src/cumbersome.f90 -o cumbersome
rule_2 = ./cumbersome
rule_3 = gcov -o obj/ src/cumbersome.f90 src/nested-1/first_dep.f90
rule_4 = mkdir -p coverage-reports
rule_5 = FoBiS.py rule -gcov_analyzer coverage-reports Coverage-Analysis
rule_6 = rm -f *.gcov
```
#### A note on the coverage pie charts

In the examples linked above you can see nice pie charts representing the covered and uncovered parts of the code. This charts are generated by means of the `google chart API` through the `pygooglechart` python module, see the [[Requirements]].
