# Install any python version without a package manager

## Installation of Pyenv
[Official Installation](https://github.com/pyenv/pyenv#installation)
## Installation for Ubuntu
Adding commands to `~/.bashrc`
```sh
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
echo 'command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(pyenv init -)"' >> ~/.bashrc
```
Add following commands to `~/.profile`
```sh
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.profile
echo 'command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.profile
echo 'eval "$(pyenv init -)"' >> ~/.profile
```
### Restart bash
`exec "$SHELL"`

