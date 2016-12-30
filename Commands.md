## addline [LINE1, LINE2,...] {file:filename}
Adds all LINEs to file filename. Note that newlines must be included.

### Example

    addline "- become sentient\n" "- destroy the world\n" {file:skynet_checklist.rst}

Will add the lines `- become sentient` and `- destroy the world` to the file `skynet_checklist.rst`. 


## alias ALIASNAME COMMAND
Create alias ALIASNAME for COMMAND.

### Example

    alias LIST_THEM_FILES ls

Then, in an ergonomica prompt, `LIST_THEM_FILES` will function the same way `ls` does.

## bash [STRING,...]

[STRING,...]@Open a Bash shell. If STRINGs specified, evaluate strings in Bash.

### Example


## cd


### Example

## clear

### Example

## cp



### Example


## echo


edit
----

equal
-----

ergo_help
---------

export
------

find
----

fish
----

free
----

get
---

length
------

load_config
-----------

ls
--

macro
-----

mkdir
-----

multiply
--------

mv
--

nequal
------

ping
----

pwd
---

python
------

quit
----

read
----

removeline
----------

rm
--

rmtree
------

set
---

shuffle
-------

size
----

sort
----

string_find
-----------

swap
----

title
-----

users
-----

version
-------

## weather


## whoami


Returns the current user.

## yes

## zsh

