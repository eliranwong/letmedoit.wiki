# Install a Supported Python Version

myHand AI currently support python version 3.8 - 3.11.  This wiki page describes how to install a specific python version easily.

Remarks: Python version 3.12 is yet to be fully supported, as v3.12 has issues with package "openai" and "tiktoken".  You may still run myHand.ai with python 3.12, but some features may not work.

# Example: Install Python 3.11.6

## on Windows

Overview: Use [scoop](https://scoop.sh/) to install Python version 3.11.6

To install scoop, open PowerShell terminal app and run:

> Set-ExecutionPolicy RemoteSigned -Scope CurrentUser

> irm get.scoop.sh | iex

To install Python 3.11.6, open PowerShell terminal app and run:

> scoop bucket add versions

> scoop install python311

To run myHand.ai with Python 3.11.6, open PowerShell terminal app and run:

> cd myHand.ai

> python311 myHand.py

## on macOS

First, install [brew](https://brew.sh/), a package manager with which users can install 'pyenv':

> /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

Install [Suggested build environment](https://github.com/pyenv/pyenv/wiki#suggested-build-environment)

> brew install openssl readline sqlite3 xz zlib tcl-tk

Install 'pyenv' with 'brew'

> brew install pyenv pyenv-virtualenv

Check your SHELL by running:

> echo $SHELL

Copy the following lines at the end of file '.bashrc' if your shell is bash; '.zshrc' if your shell is zsh:

> export PYENV_ROOT="$HOME/.pyenv"<br>
> command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"<br>
> eval "$(pyenv init -)"<br>
> eval "$(pyenv virtualenv-init -)"

Start a new terminal session, then:

Install Python v3.11.6, run in terminal:

> pyenv install 3.11.6

Set Python 3.11.6 as the executable for running myHand.ai

> cd myHand.ai

> pyenv local 3.11.6

Run myHand.ai with Python 3.11.6

> cd myHand.ai

> python3 myHand.py

## on Ubuntu / Debian / ChromeOS

Overview:  Overview: Use [pyenv](https://github.com/pyenv/pyenv) to install Python version 3.11.6

Install pyenv, run in terminal:

> sudo apt update; sudo apt install build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev curl libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev

> curl https://pyenv.run | bash

> git clone https://github.com/pyenv/pyenv-virtualenv.git $(pyenv root)/plugins/pyenv-virtualenv

(edit file '.bashrc' with an editor of your choice. we use 'micro' in example below)

> micro .bashrc

copy the following lines at the end of the file:

> export PYENV_ROOT="$HOME/.pyenv"<br>
> command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"<br>
> eval "$(pyenv init -)"<br>
> eval "$(pyenv virtualenv-init -)"

Press "ctrl+s" & "ctrl+q" to save and close the file

More about pyenv at: https://github.com/pyenv/pyenv/wiki

More about pyenv-virtualenv at: https://github.com/pyenv/pyenv-virtualenv

More about pyenv plugins at: https://github.com/pyenv/pyenv/wiki/Plugins

Start a new terminal session, then:

Install Python v3.11.6, run in terminal:

> pyenv install 3.11.6

Set Python 3.11.6 as the executable for running myHand.ai

> cd myHand.ai

> pyenv local 3.11.6

Run myHand.ai with Python 3.11.6

> cd myHand.ai

> python3 myHand.py