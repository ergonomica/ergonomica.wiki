## addline [LINE1, LINE2,...] {file:filename}
Adds all LINEs to file filename. Note that newlines must be included.

### Example

    addline "- become sentient\n" "- destroy the world\n" {file:skynet_checklist.rst}

Will add the lines `- become sentient` and `- destroy the world` to the file `skynet_checklist.rst`. 


## alias ALIASNAME COMMAND
Create alias ALIASNAME for COMMAND.

### Example

    $ alias LIST_THEM_FILES ls
    $ ls
    a.txt
    b.png
    c.mp4
    $ LIST_THEM_FILES
    a.txt
    b.png
    c.mp4

## bash [STRING,...]

Open a Bash shell. If STRINGs specified, evaluate strings in Bash.

### Example

    $ ls
    this_has_text_to_find_1.txt
    this_has_text_to_find_2.txt
    this_has_text_to_find_3.txt
    this_has_text_to_find_4.txt
    $ bash "rename 's/text_to_find/been_renamed/' *.txt"
    $ ls
    this_has_been_renamed_1.txt
    this_has_been_renamed_2.txt
    this_has_been_renamed_3.txt
    this_has_been_renamed_4.txt

Thanks to [Jiaaro](http://stackoverflow.com/users/2908/jiaaro) for [this trick](http://stackoverflow.com/posts/68424/revisions).

## cd [FILE,NEWPATH,...]
Copy files.

### Example

    cd 

## clear

### Example

## cp



### Example


## echo


## edit

## equal

## ergo_help

## export


## find

## fish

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