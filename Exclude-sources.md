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
We want to exclude `foo.f90` and `bar.f`. We can just use the `--exclude` option
```bash
FoBiS.py build --exclude foo.f90 bar.f
```
FoBiS.py will recursively search for _program_ files in the directories nested in "./" and, excluding _foo.f90_ and _bar.f_, all other files will be parsed and, in case, built.
