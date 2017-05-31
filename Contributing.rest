=====
Style
=====

It's kind of a sore point in open-source projects but important nonetheless. These are the essential Ergonomica contributing style guidelines

- PyLint/PEP8 except for ones on number of class methods

Ergonomica-Specific
===================

How to Make a Command
---------------------

Making commands is super easy in Ergonomica! All you need to do is make a Python file, with some function called :code:`main`. This function must have a docopt-adherent docstring---see docopt.org for more details. This function will accept one argument, `argc` (though it _technically_ can be anything you want to name it, this is the standard). In :code:`argc`, all function call information is passed:
- :code:`argc.args`: docopt result of parsing docstring on invocation arguments
- :code:`argc.env`: the current Ergonomica environment
- :code:`argc.stdin`: STDIN/standard in, passed as an array
- :code:`argc.namespace`: the current namespace in Ergonomica.