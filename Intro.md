Syntax
======

In Ergonomica, commands are of the form

    command arg1 arg2,...

It is common practice to allow for "options" through arguments that are preceded by a dash, like so

    ls -l


Conditional/Loop Syntax
-----------------------

If blocks
~~~~~~~~~

    if a b



Lambda Functions
----------------

Coming soon!!

For example, finding all files in the root directory matching the regular expression `e.*o`:

    find / {name:e.*o}


Piping
------

In Ergonomica, results of commands may be "piped"---the first commands output is piped into the second command's input. This may be accomplished by the syntax

    command arg1,... -> command -- ->...

The last command in the chain will have its output printed. For example,

    ls -> rm --

will remove all files in the current directory.

Operators
---------

Operators allow you to perform functions on sets of arguments being piped. An operator is used as follows:

    command arg1,... -> (operator) expression -> command --,...


Globbing
--------

We don't have it. After all, there should be one-- and preferably only one --obvious way to do it. That way is using the `find` command. For example,

Instead of 

    rm *.py

you do

    rm find {name:*.py}