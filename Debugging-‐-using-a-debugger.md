In order to investigate a particularly nasty bug or if you want to follow the execution of a piece of code step by step to understand it better, you may want to use a debugger. Since our development setup runs the Django server inside a Docker container, it is as easy as clicking "debug" in your IDE of choice, but we still have options.

# Modify your development setup to run the Django server without Docker
TODO

# Use remote debugging
You'll need an IDE that supports remote debugging.

## VSCode
I (Théo) don't use VSCode so I tested it, but [this page](https://code.visualstudio.com/docs/containers/debug-python) should be a good start.

## PyCharm
You'll need PyCharm professional since the remote docker interpreter feature is not available in the free community edition.

The main documentation page is [here](https://www.jetbrains.com/help/pycharm/using-docker-compose-as-a-remote-interpreter.html#docker-compose-remote).