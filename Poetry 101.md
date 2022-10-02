# Package Dependency Management with Poetry

## Installation of Poetry in a separate venv
[Instructions from the official website here](https://python-poetry.org/docs/#installing-with-the-official-installer)

**For Linux/Ubuntu**
```sh
curl -sSL https://install.python-poetry.org | python3 -
```
Follow the on screen instructions after the output `Installing Poetry (1.2.1): Done`, the version of poetry might be different.
```sh
# Add Poetry's bin directory to the PATH environment variable of the shell configuration to execute poetry
# replace my username with yours in the command below
export PATH="/home/shamik/.local/bin:$PATH"

# test that everything is set up by running the following
poetry --version
# it should output something like this Poetry (version 1.2.1)
```
**Default poetry installation path**
```~/.local/share/pypoetry```

Now poetry can be executed in the native shell, however, if you open a new shell it won't be available and you will have to add Poetry's bin directory to the PATH environment variable in the shell configuration file.
To resolve the issue of exporting poetry path every time we open a shell, we can set it permanently in `~/.bashrc`. Add the following to the end of the `~/.bashrc`.
```sh
# initialising poetry
# replace my username with yours in the command below
export PATH="/home/shamik/.local/bin:$PATH"
```


**Update Poetry**
```sh
poetry self update
# can be used to specify a particular version also 
poetry self update 1.2.1
```
**Uninstalling Poetry**
```sh
curl -sSL https://install.python-poetry.org | python3 - --uninstall
```
## Create a new Poetry Project
```sh
# poetry new <project name>
poetry new my_poetry
```
This creates a new directory `my_poetry` which has the following structure. Notice that the package name is by default `my_poetry`.

![Poetry Project Structure](https://github.com/shamik-biswas-rft/CodeSnippets/blob/main/images/poetry/poetry_project_structure.png)

To create a new poetry project with a different package name.
```sh
# poetry new <project name> --name <package name>
poetry new my_poetry --name mypoetry
```
This creates a new directory `my_poetry` which has the following structure. Notice that the package name is not default but what you set it to be `mypoetry`.

![Poetry Project Structure With Specific Package Name](https://github.com/shamik-biswas-rft/CodeSnippets/blob/main/images/poetry/poetry_project_structure_with_specific_package_name.png)

However, if one wants to house all the code under a particular folder called, for instance `src`, then while making a new poetry project one can specify the same.
```sh
# poetry new <project name> --src
poetry new my_poetry --src
```
This creates a new directory `my_poetry` which has the following structure. Notice that the package name is default but it's inside the `src` folder.

![Poetry Project Structure With Specific Package Name](https://github.com/shamik-biswas-rft/CodeSnippets/blob/main/images/poetry/poetry_project_structure_with_src.png)


