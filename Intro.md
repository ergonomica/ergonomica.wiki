**NOTE:** In this guide, '.:' represents an Ergonomica prompt.

Ergonomica tries to find a balance between traditional POSIX argument specifications and more modern, standardized, functional programming language features. 

Commands
========

Commands accept normal POSIX-style command-line arguments. Here's an example:

```
Naval Fate.

Usage:
  naval_fate ship new <name>...
  naval_fate ship <name> move <x> <y> [--speed=<kn>]
  naval_fate ship shoot <x> <y>
  naval_fate mine (set|remove) <x> <y> [--moored|--drifting]
  naval_fate -h | --help
  naval_fate --version

Options:
  -h --help     Show this screen.
  --version     Show version.
  --speed=<kn>  Speed in knots [default: 10].
  --moored      Moored (anchored) mine.
  --drifting    Drifting mine.
```

Although this syntax is based on what is standard in UNIX man pages, the official standard that Ergonomica uses is 
Normal commands are of the format you'd expect. For example:

```
.: ls
a.txt
b.jpeg
.
.
.

.: whoami
lschumm
```

Flags also work how you'd expect them to:
 
```
.: ls --date
1991-02-20 00:13:37 a.txt
.
.
.
```

and you can separate multiple commands with a semicolon (;)

.. code::

   cd /;ls

Functions
=========

Functions may be defined in Ergonomica. The general syntax for defining a function in Python is:

```
def function_name COMMAND_ARGUMENT_SYNTAX
   FUNCTION ARGS...
   FUNCTION2 ARGS2...
```

Ergonomica uses whitespace, similar to Python. **Note that the only indentation that Ergonomica currently supports is 3 spaces.**

For example, here is a definition of a `ls` wrapper command:

```
def ls_wrapper DIRECTORY [--show-the-date]
   if $--show-the-date {ls $DIRECTORY --date} {ls $DIRECTORY}
```

Expressions + Lambda Functions
==============================

Ergonomica has, true to s-expression syntax, ways of inserting the results of commands or variables, as well as inserting anonymous functions. For example, the `if` command accepts two function names as arguments, like so

```
.: if true ls
=> a.txt
   b.rst
   .
   .
   .
```

You can also insert functions defined within parentheses ( () ):

```
.: if true (print a)
   => a
.: if false (print b)
```

as well as values of expressions

```
.: if true (print $(whoami))
   => lschumm
````