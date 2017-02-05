To customize Ergonomica, you can edit the file `~/.ergo/.ergo_profile`. You may use the following commands  in `.ergo_profile`:

## Comments
Comments begin with a \#. Blank lines are also ignored.

### Example

    # editor power
    EDITOR emacs

## EDITOR editorname
Sets the default editor (used in the `edit` command). Defaults to suplemon.

### Example

    EDITOR emacs


## PROMPT prompt_string
Sets the prompt string (`PS1` on bash). `\h` and `\w` work the same way.

### Example

    PROMPT (\h)@(\w)$


On running ergonomica, this yields something like:

    (gvanrossum)@(/usr/local/bin)$


## ALIAS aliasname IS command
Makes an `alias` for a `command` (loaded on each session).

### Example

    ALIAS list_them_files IS ls

In an ergonomica prompt,

    $ list_them_files
    a.txt
    b.rst
    c.png

## PATH path
Sets the `PATH` for Ergonomica to `path`.

### Example

    PATH /usr/local/bin /usr/bin /bin /usr/sbin /sbin /opt/X11/bin

## VAR
Defines a variable in the Ergonomica namespace.

    VAR name IS value

### Example

    VAR is_ergonomica_awesome 1

Then, in an ergonomica prompt,

    $ val is_ergonomica_awesome
    1


## Macro string replacement_string.
Defines a text macro. Warning: replaces all instances of characters. Be careful.

### Example

   MACRO o_ss ő

Then, in an ergonomica prompt,

   $ echo "Paul Erdo_sss was the greatest mathematician that ever lived."
   Paul Erdős was the greatest mathematician that ever lived. 

## THEME item color
Sets the theme of ergonomica. Colors that you can change are:
- files (such as displayed in `ls`)
- match (displayed in things like `string_match`)

### Example

   THEME files RED

Then, in an ergonomica prompt, `ls` will appear red.

# Example config files
- [@lschumm's .ergo_profile](https://github.com/lschumm/.ergo_profile)