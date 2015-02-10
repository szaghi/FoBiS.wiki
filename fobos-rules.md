### Rules: using fobos file for performing minor (repetitive) tasks
Among the others, one useful feature of GNU Make is the ability to perform heterogeneous tasks other than the code building. In general, a _makefile_ can contain generic _rules_ designed to perform any kind of tasks (not only to compile and link codes), e.g. it is often useful to define rule for creating documentation or to generate an archive containing the whole project, just to cite the two most common minor-tasks performed. The fobos file has a similar feature.

For both single and many building-modes fobos file, it is possible to define as many _rules_ as you want by means of a special set of fobos sections. The name of such a section _must_ start with the prefix _rule-_ and can have many defined options named with the starting prefix _rule_ containing the commands that must be executed. For example
```ini
...
[rule-makedoc]
help = Rule for building documentation from source files
rule = doxygen doxy.config
...
[rule-maketar]
quiet   = True
help    = Rule for building project archive
rule_rm = rm -f project.tar
rule_mk = tar cf project.tar *
...
```
this defines two (auto explicative) rules. Note that three different options can be defined: _help_ contains the help message describing the aim of the rule, _quiet_ makes less verbose the output of rules execution and list (suppressing the commands printing, it overrides the -q switch of CLI) and _rule_ that actually defines the rule's commands. Note also that if more than one options have the same name, only the last command is executed. In order to use the defined rules, FoBiS.py must be invoked by means of _rule_ execution: the rules are not usable in the _build_ and _clean_ executions switches. The _rule_ execution has the following CLI:
```bash
FoBiS.py rule -h
```
This will echo:
```bash
usage: FoBiS.py rule [-h] [-f FOBOS] [-ex RULE] [-ls]

optional arguments:
  -h, --help            show this help message and exit
  -f FOBOS, --fobos FOBOS
                        Specify a "fobos" file named differently from "fobos"
  -ex RULE, --execute RULE
                        Specify a rule (defined into fobos file) to be
                        executed
  -ls, --list           List the rules defined into a fobos file
  -q, --quiet           Less verbose than default
```
Assuming to have defined the 2 rules of the example above, to list the defined rules type
```bash
FoBiS.py rule --list
```
This will echo:
```bash
The fobos file defines the following rules:
 - "makedoc" Rule for building the documentation from source files
       Command => doxygen doxy.config
  - "maketar" Rule for building project archive
```
To execute one rule type
```bash
FoBiS.py rule --execute makedoc
```
Note that if a typo is made when selecting the rule, an error message is prompted
```bash
FoBiS.py rule --execute makedocs
```
This will echo:
```bash
Error: the rule "makedocs" is not defined into the fobos file. Defined rules are:
  - "makedoc" Rule for building the documentation from source files
       Command => doxygen doxy.config
  - "maketar" Rule for building project archive
```
