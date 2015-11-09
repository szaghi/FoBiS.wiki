Here the main features are listed whereas for a complete list read all the documentation material (examples, wiki, etc...).

* [X] Automatic parsing of files for dependency-hierarchy creation in case of _use_ and _include_ statements;
* [X] automatic building of all _programs_ found into the root directory parsed or only a specific selected target;
* [X] avoid unnecessary re-compilation (algorithm based on file-timestamp value);
* [X] simple command line interface;
* [X] friendly support for external libraries linking:
    * [X] direct linking with full libraries paths;
    * [X] relative linking via extending linker search paths;
* [ ] support for widely used compilers:
    * [X] GNU Fortran Compiler;
    * [X] Intel Fortran Compiler;
    * [X] g95 Fortran Compiler;
    * [ ] IBM XL Fortran Compiler;
    * [ ] NAG Fortran Compiler;
    * [ ] PGI Fortran Compiler;
* [X] custom compiler support;
* [X] configuration-files-free;
* [X] ... but also configuration-file driven building for complex buildings;
* [X] parallel compiling enabled by means of concurrent `multiprocessing` jobs;
* [X] advanced automatic (re-)building algorithms:
    * [X] automatic (re-)building when compiling flags change with respect the previous building;
    * [X] automatic (re-)building when linked library change;
    * [X] automatic building of projects upon which the actual project depends;
* [X] advanced automatic micro-atomic introspective unittest support by means of *doctests*;
* [X] generation of GNU Make makefile with rules fully supporting dependency-hierarchy for _make-irreducible users_;
* [X] easy-extensible;
* [X] well integrate with a flexible pythonic pre-processor, [PreForM.py](https://github.com/szaghi/PreForM).

Any feature request is welcome.
