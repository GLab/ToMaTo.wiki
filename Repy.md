# Repy
Repy is a turing-complete subset of Python that allows to run in a sandboxed environment.

## Python and Repy
The Python programming language is documented at [docs.python.org/reference](http://docs.python.org/reference/index.html).
Repy is a reduced version of the Python programming language that allows to run scripts in a sandboxed environment. Repy is part of the [Seattle Testbed](http://seattle.cs.washington.edu) and has an [extensive documentation](http://seattle.cs.washington.edu/wiki/ProgrammersPage) in the Seattle Wiki.

## Difference between Repy and Python
* No imports, no external libraries. The `import` statement is forbidden in Repy.
  Some functionality from Python libraries is made available via special identifiers. (see below)
* No `global` variables. Instead Repy has a dictionary `mycontext` that can be used to store global variables.
* No user input via `input` or `raw_input`.
* Some Python builtins are not available. The most important are 
  * `eval` and `execfile`
  * `lambda`
  * `reload`
  * `reversed` and `sorted`
  * `staticmethod`
  * `super`
  * `unicode`
  * `yield`
* Parameters are passed as `callargs` instead or `sys.argv` and start with index 0 instead of 1 (`sys.argv[0]` is the script itself).

## Methods available to Repy scripts


## ToMaTo library