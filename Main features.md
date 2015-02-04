Here the main features are listed whereas for a complete list read all the documentation material (examples, wiki, etc...).

* [X] Automatic parsing of files for dependency-hierarchy creation in case of _use_ and _include_ statements;
* [X] automatic building of all _programs_ found into the root directory parsed or only a specific selected target;
* [X] avoid unnecessary re-compilation (algorithm based on file-timestamp value);
* [X] simple command line interface;
* [ ] support for widely used compilers:
    * [X] Intel, GNU and g95 Fortran Compilers;
    * [ ] IBM XL Fortran Compiler;
    * [ ] NAG Fortran Compiler;
    * [ ] PGI Fortran Compiler;
* [X] custom compiler support;
* [X] configuration-files-free;
* [X] ... but also configuration-file driven building for complex buildings;
* [X] parallel compiling enabled by means of concurrent *multiprocesses* jobs;
* [X] generation of GNU Make makefile with rules fully supporting dependency-hierarchy for _make-irriducible users_;
* [X] easy-extensible: FoBis.py is just a less-than 1000 lines of Python statements... no bad for a poor-make-replacement;
* [X] well integrate with a flexible pythonic pre-processor, [PreForM.py](https://github.com/szaghi/PreForM).

Any feature request is welcome.
