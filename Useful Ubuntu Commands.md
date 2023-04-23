# Useful Ubuntu Commands

## To configure a default Ubuntu editor
```sh
sudo update-alternatives --config editor
```
## Environment variables
Checking and adding environment variables.
### To print all environment variables
```sh
printenv
```
### To print a specific environment variable(HOME)
```sh
printenv HOME
```
```sh
echo $HOME
```
### To print a specific environment variable(PATH)
```sh
printenv PATH
```
```sh
echo $PATH
```
### To print a multiple environment variables(HOME & PATH)
```sh
printenv HOME PATH
```
### Adding a specific path to the $PATH environment variable
```sh
# replace my username with yours in the command below
export PATH="/home/shamik/.local/bin:$PATH"
```
### To set an envrionment permanently
In order to configure a new environment variable to be persistent, we’ll need to edit the Bash configuration files. This can be done through three different files, depending on exactly how you plan to access the environment variable.

* `~/.bashrc` – Variables stored here will reside in the user’s home directory and are only accessible by that user. The variables get loaded any time a new shell is opened.
* `/etc/profile` – Variables stored here will be accessible by all users and are loaded whenever a new shell is opened.
* `/etc/environment` – Variables stored here are accessible system-wide.
#### Add it to `~/.bashrc`, accessible only by the user
```sh
# replace my username with yours in the command below
export PATH="/home/shamik/.local/bin:$PATH"
```
#### Add it to `/etc/profile`, accessible to all users
```sh
# replace my username with yours in the command below
export PATH="/home/shamik/.local/bin:$PATH"
```
#### Add it to `/etc/environment`, accessible system-wide
```sh
# replace my username with yours in the command below
PATH="/home/shamik/.local/bin:$PATH"
```

## Delete Multiple files without removing the directory
```sh
rm -r <path of the folder>
```
# if you get the error that the argument list is too long because of the number of files being too many then do the following
```sh
find <path of the folder> -type f -exec rm {} +
```
