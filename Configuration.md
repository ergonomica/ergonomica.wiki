## EDITOR editorname
Sets the default editor (used in the `edit` command). Defaults to suplemon.

### Example

    EDITOR emacs


## PROMPT prompt_string
Sets the prompt string (PS1 on bash). \h and \w work the same way.

### Example

    PROMPT (\h)@(\w)$


On running ergonomica, this yields something like:

    (gvanrossum)@(/usr/local/bin)$


## ALIAS 
Makes an alias for a command (loaded on each session).

    ALIAS aliasname IS command


elif line[0] == "ALIAS":
try:
environment.verbs[line[1].split()[0]] = environment.verbs[line[1].split()[1]]
except KeyError:
print("[ergo: AliasError]: No such command '%s'." % line[1].split()[1])
elif line[0] == "PATH":
environment.PATH += os.pathsep + line[1].replace(" ", os.pathsep)
elif line[0] == "VAR":
environment.namespace[line[1].split(" IS ")[0]] = line[1].split(" IS ")[1]
elif line[0] == "MACRO":
environment.macros[line[1].split(" IS ")[0]] = line[1].split(" IS ")[1]
elif line[0] == "THEME":
environment.theme[line[1].split(" IS ")[0]] = Fore.__dict__[line[1].split(" IS ")[1]]
#elif line[0][0] == "#":
#    pass
else:
print("[ergo: ConfigError]: Error in .ergo_profile, line='%s'. Line not loaded." % (" ".join(line)))
except:
print("[ergo: ConfigError]: Error in .ergo_profile, line='%s'. Line not loaded." % (" ".join(line)))