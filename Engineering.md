This page details all engineering of Ergonomica. Absolutely none of this page is required to use the Ergonomica language-it's simply documentation for engineers or potential contributors.

How It Works
============

Ergonomica works by first reading user text input through a `prompt_toolkit` `input` instance. Once this is performed, the command in question is split by `->` characters, and each statement is evaluated seperately.

There are 2 majorly important things in running Ergonomica—the environment and pipeline. The environment is a series of variables that vary by terminal session:

```
class Environment(object):
    """The Ergonomica session environment class."""
    def __init__(self):
        self.run = True
        self.directory = os.getcwd()
        self.user = getpass.getuser()
        self.home = os.getenv(key="HOME")
        self.verbs = {}
        self.namespace = {}
        self.EDITOR = "emacs"
        self.prompt = "[\\u@\\w]\n$ "
        self.editor_mode = False
```


The pipeline is all output that's been received during the session; this is what makes piping possible. It is defined as such:

```
class Pipeline:
    def __init__(self):
        pass
    
class StaticPipeline(Pipeline):
    def __init__(self):
        self.args = [None, None]
        self.kwargs = [None, None]
    def getstack_args(self,index=-1):
        try:
            return self.args[index]
        except IndexError:
            return None

    def getstack_kwargs(self,index=-1):
        try:
            return self.kwargs[index]
        except IndexError:
            return None
        
    def setstack_args(self,item):
        self.args.append(item)
        
    def setstack_kwargs(self, item):
        self.args.append(item)
```

The runtime, executed on each command separated by a `->`, proceeds as follows:
- 