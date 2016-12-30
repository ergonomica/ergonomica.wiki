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

## cd [DIR]
Changes to directory DIR. If none specified, changes to ~.

### Example

    $ pwd
    /opt
    $ cd metasploit-framework
    $ pwd
    /opt/metasploit-framework 

## clear
Clears the screen.

## cp [FILE,NEWPATH,...]
Copy all FILEs to their NEWPATHs.

### Example

    $ ls
    example_file.3dv
    $ cp example_file.3dv example_file_copy.3dv
    $ ls
    example_file.3dv
    example_file_copy.3dv

## echo [STRING,...]

Prints its input.

### Example

    $ echo "Hello friend." "How do you do?"
    Hello friend.
    How do you do?

## edit [FILE,...]
Edit FILEs. Uses EDITOR set in .ergo_profile.

### Example

    $ edit a.txt
    <editor session started>

## equal ITEM1 ITEM2
Returns ITEM1==ITEM2.

### Example

    $ equal 1 1
    True
    $ equal 1 2
    False

## help [COMMAND,...]
Display all ergonomica commands. If COMMANDs specified, returns the docstrings and arguments for them.

### Example

```
$ help
whoami                     |               Return the user.
set {KEY:VALUE,...}        |   Set the value of a variable.
shuffle [VARNAME,...]      |    Get the value of a variable
help [COMMAND,...]         |                Ergonomica help
mkdir [DIR,...]            |                     Make DIRs.
fish [STRING,...]          |  Open a Fish shell. If STRINGs specified, evaluate strings in Fish.
move [FILE,NEWPATH,...]    |                    Move files.
string_find [DIR=.] {name:PATTERN=*} |  Finds all lines in files in DIR (recursively) that match PATTERN.
echo [STRING,...]          |              Prints its input.
load_config                |            Load .ergo_profile.
organize [DIR=.] {exp:expression} |  Sorts each file into a folder with name=the match of *exp* in its name.
addline [LINE1,LINE2,...] {file:filename} |        Adds all LINES to file.
yes [INT=1] {string:y
}    |       Returns a 'y' INT times.
cp [FILE,NEWPATH,...]      |                    Copy files.
randomize [VARNAME,...]    |    Get the value of a variable
find [DIR] {name:PATTERN}  |    Finds a file with a pattern
append [LINE1,LINE2,...] {file:filename} |        Adds all LINES to file.
size [STRING,...]          |              Prints its input.
quit                       |    Quits the ergonomica shell.
copy [FILE,NEWPATH,...]    |                    Copy files.
val [VARNAME,...]          |    Get the value of a variable
title TITLE                |  Set the title of the current terminal window.
removeline [LINENUM1,LINENUM2,...] {file:file} |  Remove lines with indices LINENUM from file. 
ping HOSTNAME,..           |  See if HOSTNAME is up (ping).
length [STRING,...] {name:PATTERN=*} |  Returns the length of its input.
python                     |       Drop into a python REPL.
def {KEY:VALUE,...}        |   Set the value of a variable.
version                    |  Return ergonomica version information.
exit                       |    Quits the ergonomica shell.
ls [DIR,...] {long:BOOL}   |  List files in a directory. If long, then will list last edit dates.
memory                     |  (MacOS doesn't have a free command) Return memory statics.
print [STRING,...]         |              Prints its input.
mul [STRING,...] {num:N}   |      Prints its input N times.
reload_config              |            Load .ergo_profile.
swap FILE1 FILE2           |               Swaps filenames.
sort [DIR=.] {exp:expression} |  Sorts each file into a folder with name=the match of *exp* in its name.
users                      |  Returns a list of currently logged in users.
get [VARNAME,...]          |    Get the value of a variable
read [FILE,...]            |                   Read a file.
who                        |  Returns a list of currently logged in users.
nequal STR1 STR2           |          Returns STR1 == STR2.
len [STRING,...] {name:PATTERN=*} |  Returns the length of its input.
var {KEY:VALUE,...}        |   Set the value of a variable.
pwd                        |   Print the working directory.
b [STRING,...]             |  Open a Bash shell. If STRINGs specified, evaluate strings in Bash.
let {KEY:VALUE,...}        |   Set the value of a variable.
config_reload              |            Load .ergo_profile.
rm [PATH,...]              |                  Remove files.
multiply [STRING,...] {num:N} |      Prints its input N times.
cd DIR                     |        Changes to a directory.
bash [STRING,...]          |  Open a Bash shell. If STRINGs specified, evaluate strings in Bash.
zsh [STRING, ...]          |  Open a ZSH shell. If STRINGs specified, evaluate strings in ZSH.
chdir DIR                  |        Changes to a directory.
edit [FILE,...]            |                   Edit a file.
macro CMD1 CMD2            |               Return the user.
clear                      |             Clears the screen.
list [DIR,...] {long:BOOL} |  List files in a directory. If long, then will list last edit dates.
equal [STRING,...]         |              Prints its input.
remove [PATH,...]          |                  Remove files.
cat [FILE,...]             |                   Read a file.
mv [FILE,NEWPATH,...]      |                    Move files.
alias ALIASNAME COMMAND    |  Create alias ALIASNAME for COMMAND.
switch FILE1 FILE2         |               Swaps filenames.
weather [CITYNAME,...]     |  Return the weather for all cities specified.
organise [DIR=.] {exp:expression} |  Sorts each file into a folder with name=the match of *exp* in its name.
free                       |  (MacOS doesn't have a free command) Return memory statics.
w                          |  Returns a list of currently logged in users.
directory DIR              |        Changes to a directory.
export EXP,..              |  Append a line to .ergo_profile.
mem                        |  (MacOS doesn't have a free command) Return memory statics.
config_load                |            Load .ergo_profile.
sfind [DIR=.] {name:PATTERN=*} |  Finds all lines in files in DIR (recursively) that match PATTERN.
rmtree FILE,...            |  Removes the entire directory path to each FILE.
$ help echo
echo [STRING,...]          |              Prints its input.
```

## export [EXP,...]
Append a line to .ergo_profile.


### Example

    $ LIST_THEM_FILES
    [ergo: CommandError]: No such command ‘LIST_THEM_FILES’.
    $ export ALIAS LIST_THEM_FILES IS ls
    $ load_config
    $ LIST_THEM_FILES
    a.txt
    z.3dv
    totally_safe_windows_cleaner.bat

## find [DIR] {name:PATTERN}
Finds a file with name matching PATTERN. If no DIR specified, chooses current directory.

### Example

    $ ls
    a_test_this_is.vba
    a_cool_code.asm
    this_doesnt_match.md
    $ find {name:a.*a}
    a_test_this_is.vba
    a_cool_code.asm


## fish [STRING,...]
Open a Fish shell. If STRINGs specified, evaluate strings in Fish.

### Example

    $ fish
    Welcome to fish, the friendly interactive shell
    Type help for instructions on how to use fish
    ⋊> ~ 

## free
(MacOS doesn't have a free command) Return memory statics.

### Example

    $ free
    Wired Memory:		1144 MB
    Active Memory:		1075 MB
    Inactive Memory:	        994 MB
    Free Memory:		29 MB
    Real Mem Total (ps):	208.793 MB

## get[VARNAME,...]
Get the value of each VAR.

### Example

    $ set {x:2}
    $ get x
    2

## length [STRING,...]
Returns the number of arguments passed.

### Example

    $ length 1 2 3
    3

## load_config
Load .ergo_profile.

### Example

    $ LIST_THEM_FILES
    [ergo: CommandError]: No such command ‘LIST_THEM_FILES’.
    $ export ALIAS LIST_THEM_FILES IS ls
    $ load_config
    $ LIST_THEM_FILES
    a.txt
    z.3dv
    totally_safe_windows_cleaner.bat


## ls [DIR,...] {long:BOOL}
List files in a directory. If long, then will list last edit dates.

### Example

    $ ls
    Pictures
    Public
    quantum
    ROMs
    Stats
    suplemon
    tiny5
    $ ls {long:t}
    2015-07-08 18:33:09 Pictures
    2015-07-08 18:33:09 Public
    2016-12-27 22:43:19 quantum
    2016-11-25 12:08:05 ROMs
    2016-09-29 23:43:17 Stats
    2016-12-28 13:59:21 suplemon
    2016-12-15 09:59:56 tiny5

## macro STRING REPLACEMENT_STRING
Defines a text macro.


### Example

     $ echo hallo
     hallo
     $ macro a ab
     $ echo hallo
     habllo
     
## mkdir [DIR,...]
Make DIRs.

### Example
     $ ls
     .
     ..
     tumblewe.ed
     $ mkdir house
     $ ls
     house
     tumblewe.ed
     $ cd house
     $ ls
     .
     ..


## multiply [STRING,...] {num:N}
Prints its input N times.

### Example
    
    $ ls
    hello.txt
    world.app
    $ ls -> multiply --arg {num:2}
    hello.txt
    world.app
    hello.txt
    world.app 

## mv [FILE,NEWPATH,…]
Move FILEs to their NEWPATHs.

### Example

    $ ls
    graham_chapman
    john_cleese
    terry_gilliam
    eric_idle
    terry_jones
    michael_palin
    $ ls -> (map) x + ‘.py’ -> (splice) -> mv —arg
    $ ls
    graham_chapman.py
    john_cleese.py
    terry_gilliam.py
    eric_idle.py
    terry_jones.py
    michael_palin.py

## nequal STR1 STR2
Returns STR1 == STR2.

### Example

    $ nequal terry_gilliam michael_palin
    True
    $ nequal graham_chapman graham_chapman
    False

## ping [HOSTNAME,...]
See if HOSTNAME is up (ping).

### Example
    
    $ ping 8.8.8.8
    PING 8.8.8.8 (8.8.8.8): 56 data bytes
    64 bytes from 8.8.8.8: icmp_seq=0 ttl=43 time=114.725 ms
    
    --- 8.8.8.8 ping statistics ---
    1 packets transmitted, 1 packets received, 0.0% packet loss
    round-trip min/avg/max/stddev = 114.725/114.725/114.725/0.000 ms
    8.8.8.8 is up 



## pwd
Print the working directory.

### Example
    
    $ pwd
    /opt
    $ cd metasploit-framework
    $ pwd
    /opt/metasploit-framework


## python [STRING,...]
Drop into a python REPL. If STRINGs specified, just execute them in Python.

### Example

    $ python 
    >>> 


## quit
Quits the ergonomica shell.

### Example

    $ echo hi
    hi
    $ quit
    <back to previous shell>

## read [FILE,...]
Read all FILEs.

### Example

    $ read shopping_list.rst
    - milk
    - eggs
    - bacon
    - bread
    - kilowatt laser

## removeline [LINENUM,LINENUM,...] {file:file}
Remove lines with indices LINENUM from file.

### Example

    $ read we_are_number_one.txt
    Hey!
    We are Number One
    Hey!
    We are Number One
    Now listen closely
    Here's a little lesson in trickery
    This is going down in history
    If you wanna be a Villain Number One
    You have to chase a superhero on the run
    $ removeline 0 2 {file:we_are_number_one.txt}
    $ read we_are_number_one.txt
    We are Number One
    We are Number One
    Now listen closely
    Here's a little lesson in trickery
    This is going down in history
    If you wanna be a Villain Number One
    You have to chase a superhero on the run

## rm [FILE,...]
Remove FILEs (works for directories as well)

### Example

    $ ls
    trickery_lesson.mp4
    dont-touch-that.crunch    
    superhero.run
    $ rm dont-touch-that.crunch
    $ ls
    trickery_lesson.mp4
    superhero.run

## rmtree FILE,…
Removes the entire directory path to each FILE.    

### Example

## set

### Example



## shuffle

### Example


## size

### Example


## sort

### Example


## string_find

### Example


## swap

### Example


## title

### Example


## users

### Example


## version

### Example


## weather

### Example


## whoami

### Example


Returns the current user.

## yes

## zsh [STRING,...]
Open a ZSH shell. If STRINGs specified, evaluates strings in ZSH.

### Example