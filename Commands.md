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

### write [LINE,...] {out:file}
Write all LINEs to file.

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

## rmtree [FILE,...]
Removes the entire directory path to each FILE.    

### Example

    $ ls
    a
    b
    $ ls a
    example.txt
    $ rmtree a/example.txt
    $ ls
    b

## set {KEY:VALUE,...}
Set the value of each KEY to its corresponding VALUE.

### Example

    $ set is_ergonomica_awesome 1
    $ get is_ergonomica_awesome
    1


## shuffle [STRING,...]
Shuffle all input.

### Example

    $ shuffle 1 2 3
    3 1 2

## size [FILE,...] {unit:UNIT}
Prints the size of each file. If unit specified, displays size in that unit (B, kB, MB,...).

### Example

    $ size letter.txt 1hr_drone.3dv
    letter.txt : 2 kilobyte(s)
    1hr_drone.3dv : 20 gigabyte(s)

## sort [DIR=.] {exp:expression}
Sorts each file into a folder with name=the match of *exp* in its name.

### Example

    $ ls
    a.txt
    abel.txt
    annie.txt
    beth.txt
    $ sort {exp:.}
    $ ls
    a
    b
    $ ls a
    a.txt
    abel.txt
    annie.txt
    $ ls b
    beth.txt

## string_find [DIR=.] {name:PATTERN=*}
Finds all lines in files in DIR (recursively) that match PATTERN.

### Example

    $ ls
    a.txt
    b.txt
    $ string_find {name:example}
    a.txt, line 2
    this is an example
    b.txt, line 34
    exam + ple = example

## swap FILE1 FILE2
Swaps filenames of FILE1 and FILE2.

### Example

    $ read a.txt b.txt
    hello
    goodbye
    $ swap a.txt b.txt
    goodbye
    hello

## title TITLE
Set the title of the current terminal window to TITLE.

### Example

    title cool_process
    <title of terminal window is now cool_process>

## users

Returns a list of currently logged in users.

### Example

    $ users
    13:40  up  2:59, 8 users, load averages: 3.46 3.26 2.67
    USER     TTY      FROM              LOGIN@  IDLE WHAT
    lschumm  console  -                10:42    2:58 -
    lschumm  s000     -                13:25      15 /usr/bin/python /usr/local/bin
    lschumm  s001     -                13:25      10 /usr/bin/python /usr/local/bin
    lschumm  s002     -                13:40       - /usr/bin/python /usr/local/bin
    lschumm  s003     -                13:40       - w
    lschumm  s005     -                10:59    2:23 emacs cp.py
    lschumm  s006     -                11:15    2:25 /usr/bin/python /usr/local/bin
    lschumm  s021     -                12:09       - emacs test.py


## version
Return ergonomica version information.

### Example

    $ version
    Ergonomica 1.0.0-beta.17 (edffd7d).


## weather [CITYNAME,…]
Return the weather (wttr.in) for all cities specified.


### Example

```
$ weather chicago
Weather for City: Chicago, United States of America

    \  /       Partly cloudy
  _ /"".-.     19 – 30 °F     
    \_(   ).   → 12 mph       
    /(___(__)  9 mi           
               0.0 in         
                                                       ┌─────────────┐                                                       
┌──────────────────────────────┬───────────────────────┤ Fri 30. Dec ├───────────────────────┬──────────────────────────────┐
│           Morning            │             Noon      └──────┬──────┘    Evening            │            Night             │
├──────────────────────────────┼──────────────────────────────┼──────────────────────────────┼──────────────────────────────┤
│               Overcast       │               Overcast       │               Overcast       │               Overcast       │
│      .--.     15 – 30 °F     │      .--.     19 – 30 °F     │      .--.     21 – 30 °F     │      .--.     17 – 28 °F     │
│   .-(    ).   → 18 – 21 mph  │   .-(    ).   → 14 – 16 mph  │   .-(    ).   ↑ 12 – 15 mph  │   .-(    ).   ↑ 16 – 26 mph  │
│  (___.__)__)  6 mi           │  (___.__)__)  6 mi           │  (___.__)__)  6 mi           │  (___.__)__)  6 mi           │
│               0.0 in | 0%    │               0.0 in | 0%    │               0.0 in | 0%    │               0.0 in | 0%    │
└──────────────────────────────┴──────────────────────────────┴──────────────────────────────┴──────────────────────────────┘
                                                       ┌─────────────┐                                                       
┌──────────────────────────────┬───────────────────────┤ Sat 31. Dec ├───────────────────────┬──────────────────────────────┐
│           Morning            │             Noon      └──────┬──────┘    Evening            │            Night             │
├──────────────────────────────┼──────────────────────────────┼──────────────────────────────┼──────────────────────────────┤
│               Overcast       │               Overcast       │               Overcast       │    \  /       Partly cloudy  │
│      .--.     28 – 35 °F     │      .--.     24 – 35 °F     │      .--.     30 – 33 °F     │  _ /"".-.     24 – 32 °F     │
│   .-(    ).   ↗ 14 – 16 mph  │   .-(    ).   ↗ 17 – 21 mph  │   .-(    ).   → 11 – 13 mph  │    \_(   ).   → 10 – 11 mph  │
│  (___.__)__)  6 mi           │  (___.__)__)  6 mi           │  (___.__)__)  6 mi           │    /(___(__)  6 mi           │
│               0.0 in | 0%    │               0.0 in | 0%    │               0.0 in | 0%    │               0.0 in | 0%    │
└──────────────────────────────┴──────────────────────────────┴──────────────────────────────┴──────────────────────────────┘
                                                       ┌─────────────┐                                                       
┌──────────────────────────────┬───────────────────────┤ Sun 01. Jan ├───────────────────────┬──────────────────────────────┐
│           Morning            │             Noon      └──────┬──────┘    Evening            │            Night             │
├──────────────────────────────┼──────────────────────────────┼──────────────────────────────┼──────────────────────────────┤
│               Cloudy         │               Cloudy         │     \   /     Clear          │     \   /     Clear          │
│      .--.     21 – 28 °F     │      .--.     30 – 35 °F     │      .-.      24 – 33 °F     │      .-.      23 – 32 °F     │
│   .-(    ).   ↑ 7 – 10 mph   │   .-(    ).   ↑ 8 – 10 mph   │   ― (   ) ―   ↖ 11 – 17 mph  │   ― (   ) ―   ↖ 12 – 20 mph  │
│  (___.__)__)  6 mi           │  (___.__)__)  6 mi           │      `-’      6 mi           │      `-’      6 mi           │
│               0.0 in | 0%    │               0.0 in | 0%    │     /   \     0.0 in | 0%    │     /   \     0.0 in | 0%    │
└──────────────────────────────┴──────────────────────────────┴──────────────────────────────┴──────────────────────────────┘
```

## whoami
Return the user.

### Example

    $ whoami
    torvalds

Returns the current user.

## yes [INT=1] {string:y\n}
Returns a 'y' INT times.

### Example

    $ yes 2 {string:what up\n}
    what up
    what up

## zsh [STRING,...]
Open a ZSH shell. If STRINGs specified, evaluates strings in ZSH.

### Example

    $ zsh
    Harvard-Mark-I%

## help [COMMANDNAME,...] [syntax] [commands] [list_modules]
Accepts one (1) above argument. If syntax specified, prints introduction and syntax for ergonomica. If commands specified, prints all commands. If command names are specified, prints those commands' docstrings. If list_modules specified, prints all installed modules. If no arguments passed, prints its own help (something like this description).

### Example

   $ help
   Welcome to the Ergonomica Help System! What would you like help with?

      help syntax      - print introduction and syntax for ergonomica
      help commands    - print all commands and their docstrings
      help COMMANDNAME - prints the docstring of command COMMANDNAME
      list_modules     - list all installed modules

   (you can enter multiple commands, like 'help syntax export'
   $ help ls
   ls [DIR,...] {long:BOOL}   |  List files in a directory. If long, then will list last edit dates.

   Visit https://github.com/ergonomica/ergonomica/wiki for more documentation.

   

## license [show w] [show c]
If no arguments passed, simply returns help. Passing `show w` shows the warranty of the program, and `show c` shows the copyright.

### Example

    $ license
    Welcome to the Ergonomica license interface.
    license show w - show warranty
    license show c - show terms and conditions
    $ show w
                   GNU GENERAL PUBLIC LICENSE
    		                           Version 3, 29 June 2007

     Copyright (C) 2007 Free Software Foundation, Inc. <http://fsf.org/>
      Everyone is permitted to copy and distribute verbatim copies
       of this license document, but changing it is not allowed.

                                Preamble

      The GNU General Public License is a free, copyleft license for
      software and other kinds of works.

      The licenses for most software and other practical works are designed
      to take away your freedom to share and change the works.  By contrast,
      the GNU General Public License is intended to guarantee your freedom to
      share and change all versions of a program--to make sure it remains free
      software for all its users.  We, the Free Software Foundation, use the
      GNU General Public License for most of our software; it applies also to
      any other work released this way by its authors.  You can apply it to
      your programs, too.
      .
      .
      .


    

    $ show c
    Ergonomica  Copyright (C) 2017  Liam Schumm, Andy Merrill, Dhyan Patel
