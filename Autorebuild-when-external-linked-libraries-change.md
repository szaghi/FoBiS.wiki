### The volatile libraries dependency

A helpful (thanks [Jacob](https://github.com/jacobwilliams) and [Tomas](https://github.com/Tobychev)) feature is to automatically (re-)compile your project when and external linked library changes. By default, FoBiS.py decides if the (re-)compiling is necessary only on the basis of the time-stamp correlation between sources and compiled object, but for a compiled object such as an external library this check cannot be done. However, you can trigger the automatic re-compilation setting those libraries as `volatile` by means of the `-vlibs` switch (or the equivalent fobos option).

Let us assume we have a project depending on an external library that we know it can change *suddenly*. We want FoBiS.py to automatically re-compile all whenever that library changes. To this aim we can run FoBiS.py as
```bash
FoBiS.py build -vlibs my_oscillating_library.a -cflags ...
```
The first time FoBiS.py saves into the building directory a file containing the hash of the just used library, namely `.my_oscillating_library.a.md5`. In the following buildings the re-compilation is automatically triggered if the  `my_oscillating_library.a` changes because the old hash and the actual one differ. Obviously, the hash contains always the hash of the last library linked.

There is a specific example into the examples directory.
