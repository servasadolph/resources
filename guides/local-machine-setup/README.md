# Local Computer Setup Guide

This guide prepares a Windows, macOS, or Ubuntu computer for beginner Python work.

You will:

- check whether Python is already installed;
- install Python, a text editor, and Git if needed;
- learn basic terminal and CLI commands;
- create one project environment;
- install beginner Python libraries; and
- run a small test to confirm that everything works.

This guide is for your local computer only. It does not cover SSH, remote servers, GPU machines, or server administration.

![Local Python setup flow: check tools, install what is missing, create an environment, and start coding.](../../assets/local-setup-flow.svg)

## 1. Open the right terminal

| System | Open this |
| --- | --- |
| Windows | PowerShell or Command Prompt |
| macOS | Terminal |
| Ubuntu/Linux | Terminal |

The terminal is also called the CLI (command-line interface). You type a command, press Enter, and read the result.

Useful commands:

    pwd       # show the current folder (macOS/Linux)
    cd        # move to another folder
    dir       # list files on Windows
    ls        # list files on macOS/Linux

On Windows, C:\Users\<YOUR_USERNAME>> is a local computer prompt. On macOS/Linux, $ usually means the same thing.

## 2. Check Python first

Do not install Python until you check whether it is already available.

Windows:

    python --version

macOS or Ubuntu:

    python3 --version

If you see a version such as Python 3.12.x, Python is installed. If the command is not found, or Windows opens the Microsoft Store, install Python in the next step.

## 3. Install Python if it is missing

Install Python 3.12 or a newer stable version from the official website:

https://www.python.org/downloads/

On Windows, enable Add python.exe to PATH during installation. Close and reopen the terminal, then repeat the version check.

On macOS, the official installer or Homebrew can be used:

    brew install python

On Ubuntu:

    sudo apt update
    sudo apt install -y python3 python3-pip python3-venv

## 4. Install a text editor

Install Visual Studio Code from:

https://code.visualstudio.com/

After installation, open VS Code and install the Python extension from the Extensions panel. The Jupyter extension is useful for notebooks.

## 5. Install Git

Git saves versions of your work.

- Windows: https://git-scm.com/download/win
- macOS: https://git-scm.com/download/mac
- Ubuntu:

    sudo apt install -y git

Check it:

    git --version

Set your name and email once. Replace the placeholders with your own values:

    git config --global user.name "<YOUR_NAME>"
    git config --global user.email "<YOUR_EMAIL>"

## 6. Create a project folder

Choose a place for your projects. The commands below create a folder called my_first_project in your home folder.

Windows PowerShell:

    cd $HOME
    mkdir my_first_project
    cd my_first_project

macOS or Ubuntu:

    cd ~
    mkdir my_first_project
    cd my_first_project

## 7. Create your Python environment

An environment keeps one project's libraries separate from other projects. For beginners, start with venv, which comes with Python.

Windows:

    python -m venv .venv
    .venv\Scripts\activate

macOS or Ubuntu:

    python3 -m venv .venv
    source .venv/bin/activate

When it is active, the prompt normally begins with (.venv).

Optional alternatives:

- uv is a fast modern Python tool: install it from https://docs.astral.sh/uv/ and use uv venv.
- conda is useful for data science or packages with special dependencies: install Miniforge from https://conda-forge.org/download/.

Choose one method for a project. Do not create three environments for the same project.

## 8. Install beginner libraries

With .venv active, run:

    python -m pip install --upgrade pip
    python -m pip install numpy pandas matplotlib

Save the library list:

    python -m pip freeze > requirements.txt

## 9. Run a small test

Create a file named hello.py in VS Code:

    import numpy as np
    import pandas as pd

    data = pd.DataFrame({"x": np.arange(3), "y": np.arange(3) ** 2})
    print(data)
    print("The Python environment works.")

Run it from the terminal:

    python hello.py

You should see a small table and the message The Python environment works.

## 10. Use the environment in VS Code

1. Open the project folder in VS Code.
2. Open the command palette: Ctrl+Shift+P on Windows/Linux or Cmd+Shift+P on macOS.
3. Choose Python: Select Interpreter.
4. Select the interpreter inside .venv.
5. Open a new terminal in VS Code and confirm that (.venv) appears.

For notebooks, install Jupyter support:

    python -m pip install ipykernel

Then choose the .venv interpreter as the notebook kernel.

## 11. Final check

Run these commands while the environment is active:

    python --version
    python -c "import sys; print(sys.executable)"
    python -c "import numpy, pandas, matplotlib; print('All libraries work.')"
    git --version

You are ready when:

- Python prints a version;
- the Python path points inside .venv;
- the three libraries import successfully;
- Git prints a version;
- VS Code uses the .venv interpreter; and
- requirements.txt is saved in the project.

## Common problems

| Problem | What to do |
| --- | --- |
| python opens the Microsoft Store | Install Python and turn off the Windows Python app execution aliases. |
| python is not found after installation | Close the terminal, open a new one, and try again. |
| The prompt does not show (.venv) | Activate the environment again using the command in Step 7. |
| A library cannot be imported | Check that .venv is active, then install the library with python -m pip install ... |
| VS Code uses the wrong Python | Select the interpreter inside the project's .venv folder. |
| macOS/Linux blocks system pip install | Create and activate .venv; do not install project libraries into system Python. |

## Quick rule

One project should have one folder and one environment. Check first, install only what is missing, and keep the environment's library list with the project.
