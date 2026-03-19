# UV commands

## Installing PyTorch

Add the following to the pyproject.toml for PyTorch gpu

```toml
[[tool.uv.index]]
name = "pytorch"
url = "https://download.pytorch.org/whl/cu118" or "https://download.pytorch.org/whl/cpu"
explicit = true
```

## Install PyTorch

```sh
uv add torch --index https://download.pytorch.org/whl/cpu
```

## Adding specific projects in a custom made group

```sh
uv add pandas --group <name>
```

## Creating a project with a specific python version

```sh
uv init hello_world -p 3.12
```

## Running commands without modifying the lock file

```sh
uv sync/run --frozen  
```

## Update the lock file

```sh
uv lock
```

## Update all packages

```sh
uv lock -U
```

## Check if the lock file matches the project metadata

```sh
uv sync --locked
```

## Pinning a project to a specific python version

Navigate to inside the project directory

```sh
uv python pin <python version>
```

## Adjusting python preferences

<https://docs.astral.sh/uv/concepts/python-versions/#adjusting-python-version-preferences>

## Command reference

<https://docs.astral.sh/uv/reference/cli/>
