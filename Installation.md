Mac OS X
========

Install Homebrew by running:

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Next, tap the @mtklabs homebrew tap:

```
brew tap mtklabs/tap
```

Then install ergonomica:

```
brew install ergonomica
```

Then, install the Python dependencies

```
pip install --user ptpython requests
```

Linux
=====

Install Linuxbrew by running:

```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Linuxbrew/install/master/install)"
PATH="$HOME/.linuxbrew/bin:$PATH"
```

Next, tap the @mtklabs homebrew tap:

```
brew tap mtklabs/tap
```

Then install ergonomica:

```
brew install ergonomica
```

Then, install the Python dependencies

```
pip install --user ptpython requests
```

Windows
=======

Install the Python dependencies

```
pip install --user ptpython requests
```

Download ergonomica as a [.ZIP file](https://github.com/ergonomica/ergonomica/archive/master.zip) and unzip it. Run `ergo_setup.bat`. Then, the `ergonomica` file within the unzipped directory may be run to run Ergonomica.