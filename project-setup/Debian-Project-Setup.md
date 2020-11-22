This page provides instructions for setting up this project on Debian 10+ systems, and
should work on most Debian derived Linux distros.

# Getting started

In order to get started with this project, a few tools are required on the control node.

## Python 3

On Debian 10+, it's recommended to install Python 3 using `apt`, like so:

```bash
$ sudo apt install python3
```

## virtualenv

This project uses [Poetry](https://github.com/python-poetry/poetry) to manage its Python
dependencies,

On Debian 10+, it's recommended to install Poetry by running the following command:

```bash
$ curl -sSL https://raw.githubusercontent.com/python-poetry/poetry/master/get-poetry.py | python -
```

Poetry uses the `pyproject.toml` and `poetry.lock` files to track dependencies. Install the
project dependencies, like so:

```bash
$ cd home-it
$ poetry install
```

## Test the connection via an Ansible ad-hoc command

Ansible connects to managed nodes via SSH. Load your SSH private key into `ssh-agent` by
running the following command:

```bash
$ ssh-add ~/.ssh/id_rsa
```

Ping the managed node (the Raspberry Pi 4B) to verify the connection:

```bash
$ poetry run ansible home_it -m ping
```
