This guide intends to help you get Tapir running locally on your machine and to configure your IDE. It assumes basic knowledge of common software development tools. If you have trouble understanding some of the steps, contact us by creating an [issue](https://github.com/SuperCoopBerlin/tapir/issues).

We heavily recommend developing on a Linux or MacOS system. Local development on Windows is complicated as many of the python packages we use don't support Windows directly, but you can use [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) and setup VSCode to [run in WSL](https://code.visualstudio.com/docs/remote/wsl)

# Running Tapir locally

1. Install [Docker Desktop](https://www.docker.com/).
2. Clone the git repository
3. Inside the project folder, run `docker compose up -d`. The first time may take a while, following runs will be much shorter
4. Run the following commands:
```sh
docker compose exec web poetry run python manage.py migrate
docker compose exec web poetry run python manage.py generate_test_data --reset_all
```
5. Tapir should now be accessible under http://localhost:8000. You can login with username `roberto.cortes` and password `roberto.cortes` (same as the username). 

The `web` container runs the Django dev server. Changes you apply to any relevant .py file should be visible with a page refresh.

The `vite` containers runs [Vite](https://vite.dev/). Changes made to any React file should be visible without page refresh. If your `vite` container is not running after you did `docker compose up -d`, run `docker compose run --rm vite npm install` then try `up` again.

# Setting up your development environment for Python & Django

These instructions focus on Visual Studio Code since it is the most common free IDE. If you choose to use another one, the steps will be similar but the details will of course be specific to your IDE. Feel free to add a section for your favorite IDE with configuration tips.

If you have access to a PyCharm license, it has good support for Django.

The actual Django dev server runs inside the docker container `web`, so you don't need to install the python environment on your host machine to run it. However, in order to get good support from your IDE, you'll want to have the python environment installed.

## Install Python
At the time of writing we use Python 3.13. You can check the current version from the [pyproject.toml](https://github.com/SuperCoopBerlin/tapir/blob/master/pyproject.toml) file, search for `requires-python`.

Python 3.13 may not be available in your distribution directly. For Ubuntu, you can use the [Deadsnake PPA](https://launchpad.net/~deadsnakes/+archive/ubuntu/ppa)

## Install Poetry
Follow the [official documentation](https://python-poetry.org/docs/#installing-with-the-official-installer). We recommend the "official installer" option.

Poetry is the tool we use to automatically install all the required python packages and make sure that we all use the same version of those packages.

## Install the virtual environment
From inside the project's directory, run `poetry install`. 

The installation may fail because some tools required to build the python packages are missing from your system. Starting from a fresh Ubuntu 24.04 install, the following showed up errors showed up. You may get others depending on your distribution and version.
- `error: command 'clang' failed: No such file or directory`: fixed with `sudo apt install clang`
- `Modules/common.h:15:10: fatal error: 'lber.h' file not found`: fixed with `sudo apt install libldap2-dev`
- `Modules/LDAPObject.c:16:10: fatal error: 'sasl/sasl.h' file not found`: fixed with `sudo apt install libsasl2-dev`
- `Error: pg_config executable not found`: fixed with `sudo apt install postgresql`
- `./psycopg/psycopg.h:36:10: fatal error: 'libpq-fe.h' file not found`: fixed with `sudo apt install libpq-dev`

### Use the poetry environment in VSCode
- Open the project in VSCode
- Install the python extension if you haven't already: https://marketplace.visualstudio.com/items?itemName=ms-python.python
- Run `poetry env info` and copy the "Executable" path
- Open the command palette (F1), search for "Python: Set Project environment" and input the path you copied just before
- You should be able to navigate the python code, have code completion...
- VSCode may suggestion enabling type checking with Pylance. This doesn't work well with Django models, we recommend not enabling.

## Enable automated formatting.
We format the code using [Black](https://github.com/psf/black) and recommend setting up your IDE to auto-format on save. For VSCode you can find the instructions [here](https://code.visualstudio.com/docs/python/formatting).

## Enable pre-commit checks
We use [pre-commit](https://pre-commit.com/) to make sure our code is always formatted when we commit it. Run `poetry run pre-commit install` to set it up. If you try to commit unformatted code, it will give a warning automatically.

# Setting up your development environment for Typescript and React

## Install the npm packages locally
If you already ran `docker compose up`, the `vite` container should have installed the npm packages already. If it didn't (that is, if the `node_modules` folder is missing), you can run `docker compose exec vite npm install`.

## Format your Typescript files with Prettier
Use the [Prettier Extension](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) to autoformat your Typescript files. You `settings.json` could look like this: 
```json
    "[javascript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode",
        "editor.formatOnSave": true
    },
    "[typescript]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode",
        "editor.formatOnSave": true
    },
    "[typescriptreact]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode",
        "editor.formatOnSave": true
    }
```