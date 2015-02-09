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
