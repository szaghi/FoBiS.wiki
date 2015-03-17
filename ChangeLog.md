### Version v1.6.2

Stable release. Fully backward compatible.

+ add more clear help message for general CLI;

### Version v1.6.1

Stable release. Fully backward compatible.

+ fix bug on makefile: reintroduced makefile saving;

### Version v1.6.0

Stable release. Fully backward compatible.

+ strong improve of `-gcov-analyzer`;

### Version v1.5.9

Stable release. Fully backward compatible.

+ fix bug on decode byte strings;

### Version v1.5.8

Stable release. Fully backward compatible.

+ fix bug on cflags_heritage when build_dir is not present;
+ fix bug on cflags_heritage when coverage option is used;
+ add `-gcov_analyzer` intrinsic rule;

### Version v1.5.7

Stable release. Fully backward compatible.

+ fix bug on setup.py;

### Version v1.5.6

Stable release. Fully backward compatible.

+ improve coverage analysis support;

### Version v1.5.5

Stable release. Fully backward compatible.

+ add `-graph` build option;
+ add `-coverage` build option;
+ fix bug on compile-include-command construction (missing white space);
+ add unittest for testing the exclusion of non default extensions, e.g. `.f90~`;

### Version v1.5.4

Stable release. Fully backward compatible.

+ add `-ford` intrinsic rule;

### Version v1.5.3

Stable release. Fully backward compatible.

+ modify `dependon` option: now it is no longer necessary to define `libs =...` or `ext_libs =...` that are automatically set by the `dependon` value;

### Version v1.5.2

Stable release. Fully backward compatible.

+ add verbose mode: more verbose than `quiet=False` selection;
+ when `dependon` is used the `build_dir` and `mod_dir` of each dependency is automatically added to the main project, thus the user is not longer constricted to explicitly set them;
+ add Izaak as contributor (sorry for delay...);

### Version v1.5.1

Stable release. Fully backward compatible.

+ make `dependon` option a list accepting any number of dependencies.
+ fix bugs on intrinsic modules usage;
+ modify missing dependencies handling: only print a warning, but the building tries to go on...

### Version v1.5.0

Stable release. Fully backward compatible.

+ add interdependency fobos projects via `dependon` option.

### Version v1.4.3

Stable release. Fully backward compatible.

+ add volatile external libraries with md5sum check triggering re-building also for library linked by means of -L -l switches;

### Version v1.4.2

Stable release. Fully backward compatible.

+ correct a bug on utils.syswork function when used with Python 3.x version;

### Version v1.4.0

Stable release. Fully backward compatible.

+ add volatile external libraries with md5sum check triggering re-building;

### Version v1.3.3

Stable release. Fully backward compatible.

+ add cflags heritage to the cleaner;

### Version v1.3.2

Stable release. Fully backward compatible.

+ sanitize builder and cleaner directories and files;
+ fix bugs into cleaner;
+ add test for cleaning;
+ add test for build bad sources;

### Version v1.3.1

Stable release. Fully backward compatible.

+ minor bugs corrections;

### Version v1.3.0

Stable release. Fully backward compatible.

+ minor bugs corrections;
+ correct PyPi install dependencies.

### Version v1.2.9

Stable release. Fully backward compatible.

+ Bug fix: the building of a library link only the target compiled object; now it is fixed linking all the compiled objects built as a dependency or as non-module procedures files; obviously, eventual programs compiled are purged out and not included into the library; consequently it is a best practice to clean the project before building a library;
+ Add cflags heritage: it is now possible to save the cflags for checking if the future (re-)buildings use different flags and, in case, force (re-)compiling all.

### Version v1.2.8

Stable release. Fully backward compatible.

+ add case insensitive switch for fobos file: `FoBiS.py --fobos_case_insensitive` makes fobos contents case insensitive, default: false, case sensitive;
+ add support for Python 3.4.x versions.

### Version v1.2.7

Add external library support. Fully backward compatible. Now the following external pre-compiled libraries linking methods are supported:

+ direct linking with full path (already supported by previous release) via `libs` option;
+ relative linking with extending linker paths (new in this release) via `lib_dir` and `ext_libs` options; each directory of the list of `lib_dir` is passed to the linker with the prefix `-L` thus the linker search into it; each libraries of the list `ext_libs` is passed to the linker wit prefix `-l` thus linker will search into its own path for the library `libmylibrary.[a|so]` where `mylibrary` is the current element of the `ext_libs` list.

### Version v1.2.6

Code completely refactored: add pybuilder script in preparation to publish on PyPi. Fully backward compatible. Installation instructions changed!

### Version v1.2.5

Add support for building projects relying on previously pre-compiled modules (`.mod`). Fully backward compatible.

### Version v1.2.4

Integrate with [PreForM.py](https://github.com/szaghi/PreForM) pre-processor. Fully backward compatible.

### Version v1.1.4

Add support for both Python 2.7+ and Python 3.x. Fully backward compatible.

### Version v1.1.3

Implement GNU Make makefile generation. Fully backward compatible.

### Version v1.0.3

First stable release.
