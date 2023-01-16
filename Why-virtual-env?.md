A python script/tool needs 2 things:
1. a python interpreter 
1. and required packages (other helper scripts)

There are now 2 Python interpreter (python 2 and python 3)

Let's say my tool requires python3 and a bunch of required packages such as "requests" for it work. I could insist that you must install Python3 and all required packages into your existing Python setup.

The problem with that: existing users that currently use Python 2 might not appreciate that (switching their interpreter from python2 to python3))
and the additional packages might also cause conflict issues. Users might currently use package 'request' of version 1.2.3 and now I am insisting that they need to install request version 4.5.6. Not cool.

So Python3 provide a feature called virtual env where one can setup an "isolated" env for a python tool that won't inteferre with current Python setup.

That is nice but it requires some additional setup. Namedly,
* create the virtual env (once)
* for each new CMD, run activate to activate the virtual env
* optionally, run deacative to disable the virtual env usage

See also: https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/