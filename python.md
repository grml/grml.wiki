# Python on grml

"[Python](http://www.python.org/) is a dynamic object-oriented
programming language that can be used for many kinds of software
development. It offers strong support for integration with other
languages and tools, comes with extensive standard libraries, and can be
learned in a few days. Many Python programmers report substantial
productivity gains and feel the language encourages the development of
higher quality, more maintainable code." --
[python.org](http://www.python.org/)

## Software

The following Debian packages are shipped with grml out-of-the-box:

- ipython: enhanced interactive Python shell
- python-profiler: deterministic profiling of any Python programs
- python-support: automated rebuilding support for python modules
- python-twisted-bin: event-based framework for internet applications
- vim-python: Vi IMproved - enhanced vi editor - with Python support

Not shipped with grml but interesting Debian packages/software anyway:

- pylint: python code static checker
- pymacs: interface between Emacs Lisp and Python
- [python-pycallgraph](http://pycallgraph.slowchop.com/): a Python
  library that creates call graphs for Python programs
- python-scipy: scientific tools for Python
- python-twisted: Event-based framework for internet applications
- [Python Sidebar for Mozilla](http://www.edgewall.org/python-sidebar/)
- python-werkzeug: a collection of utilities for WSGI applications

## Programming Python with Vim

See ':help if_pyth' in vim-python and [Programmieren mit
Vim](http://wiki.python.de/Python-Programmieren_mit_Vim) (german).

## Using ipython

[ipython](http://ipython.scipy.org/) is an enhanced interactive Python
shell. Adjust it according to your needs via ~/.ipython/ipythonrc. What
might be interesting for you not being the default:

    editor 1
    editor /usr/bin/vim.python
    logfile '~/.ipython/ipython.log'
    readline_parse_and_bind "\C-l": clear-screen
    prompt_in1 '[ip] \C_LightBlue\u@\C_White\h \Y1 \# \C_White% '
    prompt_in2 '\C_Green|\C_LightGreen\D\C_Green> '
    prompt_out '<\#> '

## Ressources

### english

- [Index of Python Enhancement Proposals
  (PEPs)](http://python.org/dev/peps/)
- [Style Guide for Python
  Code](http://www.python.org/dev/peps/pep-0008/)
- [Dive Into Python](http://diveintopython.org/)
- [Regular Expression HOWTO](http://www.amk.ca/python/howto/regex/)
- [Python Documentation](http://pydoc.gbrandl.de:3000/) (pydoc online)
- [Python Quick Reference](http://rgruet.free.fr/#QuickRef)

### german

- [Wiki.Python.de](http://wiki.python.de/)
- [Python-Forum.de](http://www.python-forum.de/)
