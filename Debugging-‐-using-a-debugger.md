In order to investigate a particularly nasty bug or if you want to follow the execution of a piece of code step by step to understand it better, you may want to use a debugger. Since our development setup runs the Django server inside a Docker container, it is as easy as clicking "debug" in your IDE of choice, but we still have options.

# Modify your development setup to run the Django server without Docker
TODO

# Use remote debugging
You'll need an IDE that supports remote debugging.

## VSCode
I (Théo) don't use VSCode so I haven't tried it, but [this page](https://code.visualstudio.com/docs/containers/debug-python) should be a good start.

## PyCharm
You'll need PyCharm professional since the remote docker interpreter feature is not available in the free community edition.

The main documentation page is [here](https://www.jetbrains.com/help/pycharm/using-docker-compose-as-a-remote-interpreter.html#docker-compose-remote).

In short, you should just need to add a remote interpreter in your PyCharm settings: 
![image](https://github.com/SuperCoopBerlin/tapir/assets/464065/968db44c-31c3-49a2-996e-97fcb9ae9623)
Select the the `web` service, then in the third step select `Virtualenv environment`. Next to the interpreter dropdown click the three dots and put in the full path to the python interpreter inside your docker container.

You need to use the path to the python interpreter that is inside the environment that was created by Poetry. You can ask Poetry for that path by running `docker compose exec web poetry show -v`, the path will be above the list of packages and will look like `/root/.cache/pypoetry/virtualenvs/tapir-9TtSrW0h-py3.11`. The path that PyCharm needs is the path to the python interpreter itself, so `/root/.cache/pypoetry/virtualenvs/tapir-9TtSrW0h-py3.11/bin/python`.