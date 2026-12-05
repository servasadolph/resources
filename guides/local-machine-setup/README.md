# Local Machine Guide: User Accounts & Software Setup

Dec 5, 2026 · @Servas Adolph

## Overview

This guide takes a complete beginner from a new computer to a working Python project. It covers Windows 10/11, macOS and Ubuntu desktop, and it only uses your own computer (no servers).

Three ideas make everything easier:

1. **Tools first.** A few programs are needed on every computer: Git, VS Code, Python, and a tool to manage environments (uv or conda).
2. **Check before you install.** Your computer may already have some of them. Step 3 shows how to check each one, so you only install what is missing.
3. **One environment per project.** An environment is a private box of Python libraries for one project. If one project needs an old version of a library, your other projects are not affected. You can make environments in three ways: **venv**, **uv** or **conda**. Step 7 helps you choose.

| Step | What you do | Time |
| --- | --- | --- |
| 1 | Set up your user account | 10 min |
| 2 | Update the system and open the terminal | 15 min |
| 3 | Check what is already installed | 5 min |
| 4 | Install only what is missing | 20 min |
| 5 | Set up Git | 5 min |
| 6 | Set up VS Code | 5 min |
| 7 | Choose your environment tool and name | 5 min |
| 8 | Create your first project (venv, uv or conda) | 15 min |
| 9 | Use the environment in VS Code and Jupyter | 5 min |
| 10 | Final check | 5 min |

**How to read the commands.** Run only the block for your system:

- **Windows:** open **PowerShell** (Start menu → type "PowerShell").
- **macOS:** open **Terminal** (`Cmd + Space` → type "Terminal").
- **Ubuntu:** open **Terminal** (`Ctrl + Alt + T`).

Type or paste one line, press Enter, and wait until the prompt comes back before the next line. Text in angle brackets, like `<Your Name>`, is a placeholder: replace it with your own value, without the brackets.

## Step 1: Your user account

The first account you create during setup is your normal account, and it is also an administrator. That is fine for a personal computer. Choose a short username with no spaces (for example `servas`), because it becomes part of your folder path and spaces break many tools.

| Task | Windows 10/11 | macOS | Ubuntu |
| --- | --- | --- | --- |
| See your username | `whoami` | `whoami` | `whoami` |
| Your home folder | `C:\Users\<you>` | `/Users/<you>` | `/home/<you>` |
| Check you are admin | Settings → Accounts → Your info shows "Administrator" | System Settings → Users & Groups shows "Admin" | `groups` shows `sudo` |
| Change password | Settings → Accounts → Sign-in options | System Settings → Users & Groups → your name | `passwd` |
| Rename the computer | Settings → System → About → Rename this PC | System Settings → General → Sharing → Local hostname | Settings → System → About → Device Name |

**Good first settings**

- Set a strong password or PIN, and turn on disk encryption (Windows: BitLocker or Device encryption; macOS: FileVault; Ubuntu: chosen during install).
- **Windows only:** show file extensions, so you can see `.py` and `.txt`. In File Explorer, click **View → Show → File name extensions**.
- **macOS only:** show hidden files in Finder with `Cmd + Shift + .` (`useful to see files like .venv and .gitignore`).

Admin rights are needed to install software. On Windows a pop-up asks "Do you want to allow this app to make changes?". On macOS and Ubuntu you type your own password after `sudo`. Nothing shows while you type a password in the terminal. This is normal.

## Step 2: Update the system and open the terminal

Update first, then install a package manager. A package manager installs software with one command, so you do not need to download installers by hand.

|  | Windows | macOS | Ubuntu |
| --- | --- | --- | --- |
| Terminal | PowerShell or Windows Terminal | Terminal (Applications → Utilities) | Terminal (`Ctrl + Alt + T`) |
| Package manager | `winget` (built in) | Homebrew (`brew`) | `apt` (built in) |

**Windows**

1. Settings → Windows Update → **Check for updates**. Restart if asked.
2. Open PowerShell and check that winget works:

```powershell
winget --version
```

If it is missing, install **App Installer** from the Microsoft Store.

**macOS**

1. System Settings → General → **Software Update**.
2. Install the Apple command line tools, then Homebrew:

```bash
xcode-select --install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew --version
```

At the end, Homebrew prints "Next steps" with two commands to add `brew` to your PATH. Copy and run them.

**Ubuntu**

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget build-essential
```

## Step 3: Check what is already installed

Before installing anything, check what your computer already has. If a command prints a version number, that tool is installed. If it prints "not found" or "not recognized", it is missing.

| Tool | What it is for | Check command | Installed looks like |
| --- | --- | --- | --- |
| Git | Saves versions of your code | `git --version` | `git version 2.47.1` |
| VS Code | Code editor | `code --version` | `1.95.3` (first line) |
| Python | Programming language | Windows: `python --version`; macOS/Ubuntu: `python3 --version` | `Python 3.12.6` |
| pip | Installs Python libraries | Windows: `python -m pip --version`; macOS/Ubuntu: `python3 -m pip --version` | `pip 24.2 from ...` |
| uv | Fast environments + libraries | `uv --version` | `uv 0.5.x` |
| conda | Environments with any Python version | `conda --version` | `conda 24.x.x` |

**Check everything at once**

Windows (PowerShell):

```powershell
foreach ($t in "git","code","python","uv","conda") {
  if (Get-Command $t -ErrorAction SilentlyContinue) { "{0,-7} OK" -f $t } else { "{0,-7} MISSING" -f $t }
}
python --version
```

macOS / Ubuntu (Terminal):

```bash
for t in git code python3 uv conda; do
  printf "%-8s " $t; command -v $t >/dev/null && echo OK || echo MISSING
done
python3 --version
```

Write down which tools say **MISSING**. You will install only those in Step 4.

**Two traps for beginners**

- **Windows:** `python` may say OK but open the **Microsoft Store** instead of printing a version. That is a shortcut, not real Python. Treat Python as missing.
- **macOS / Ubuntu:** Python is often already there, but it belongs to the system. Do not install libraries into it with `pip install`; always use an environment (Step 8).

## Step 4: Install only what is missing

Run only the lines for the tools that said **MISSING** in Step 3. If a tool is already installed, skip its line.

| Tool | Windows (PowerShell) | macOS (Terminal) | Ubuntu (Terminal) |
| --- | --- | --- | --- |
| Git | `winget install -e --id Git.Git` | `brew install git` | `sudo apt install -y git` |
| VS Code | `winget install -e --id Microsoft.VisualStudioCode` | `brew install --cask visual-studio-code` | `sudo snap install code --classic` |
| Python | `winget install -e --id Python.Python.3.12` | `brew install python@3.12` | `sudo apt install -y python3 python3-pip python3-venv` |
| uv | `winget install -e --id astral-sh.uv` | `brew install uv` | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| conda (Miniforge) | `winget install -e --id CondaForge.Miniforge3` | `brew install --cask miniforge` | see the Ubuntu block below |

**After installing: close the terminal and open a new one.** The new programs are only found in a new terminal. Then run the Step 3 check again; everything you installed should now say OK.

**Extra setup for conda (one time)**

- **Windows:** open **Miniforge Prompt** from the Start menu and run `conda init powershell`. Now conda also works in PowerShell.
- **macOS:** run `conda init "$(basename "$SHELL")"`.
- **Ubuntu:** install Miniforge with:

```bash
wget https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh -b -p ~/miniforge3
~/miniforge3/bin/conda init bash
rm Miniforge3-Linux-x86_64.sh
```

If you do not want `(base)` to appear in every terminal, run once: `conda config --set auto_activate_base false`.

**Do I need all of them?** Git, VS Code and Python: yes. For environments you need at least one of: venv (comes with Python), uv, or conda. Installing both uv and conda is fine; they do not disturb each other.

**Why Miniforge and not Anaconda?** Miniforge is the same `conda`, but it uses the free conda-forge channel and avoids Anaconda's license terms for organizations.

## Step 5: Set up Git

Git needs your name and email once, so every saved change shows who made it. Use the same email as your GitHub account. These commands are the same on all three systems.

```bash
git config --global user.name "<Your Name>"
git config --global user.email "<you@example.com>"
git config --global init.defaultBranch main
```

Set line endings once (Windows and macOS/Ubuntu save the end of a line differently):

```bash
# Windows
git config --global core.autocrlf true

# macOS and Ubuntu
git config --global core.autocrlf input
```

Check your settings:

```bash
git config --global --list
```

**GitHub (optional, to save your projects online).** Create an account at https://github.com/signup. The first time you upload a project with `git push`, a browser window opens and asks you to sign in to GitHub. Sign in once and Git remembers it.

## Step 6: Set up VS Code

Install the two extensions you need for Python (same commands on all systems):

```bash
code --install-extension ms-python.python
code --install-extension ms-toolsai.jupyter
```

| Extension | What it does |
| --- | --- |
| Python | Run and debug Python, choose your environment |
| Jupyter | Open and run `.ipynb` notebooks |

Or by hand: press `Ctrl + Shift + X` (macOS: `Cmd + Shift + X`), search the name, click **Install**.

**macOS:** if `code` says "command not found", open VS Code, press `Cmd + Shift + P`, type **Shell Command: Install 'code' command in PATH**, press Enter, then open a new Terminal.

**Two helpful settings** (`Ctrl + ,` or `Cmd + ,`): search **Auto Save** and choose `afterDelay`, so your work is saved automatically. Search **Terminal Default Profile** if you want VS Code's terminal to open PowerShell (Windows).

## Step 7: Choose your environment tool and its name

All three tools do the same main job: give each project its own Python and libraries. Pick one to start; you can learn the others later.

|  | venv | uv | conda |
| --- | --- | --- | --- |
| Comes with | Python (nothing extra) | Install uv | Install Miniforge |
| Speed | Normal | Very fast | Slower |
| Where the environment lives | Folder `.venv` inside your project | Folder `.venv` inside your project | Central folder, used by name from anywhere |
| Choose the Python version | Uses the Python you installed | Any version (`uv venv --python 3.11`) | Any version (`python=3.11`) |
| Library list file | `requirements.txt` | `pyproject.toml` + `uv.lock` | `environment.yml` |
| Best for | Learning the basics | Most new projects | Data science, scientific or non-Python packages (e.g. CUDA, GDAL) |

**Not sure? Use this rule:**

- You are learning Python for the first time → **venv**.
- You want a modern, fast setup for your own projects → **uv**.
- Your course, lab or tutorial uses `conda`, or you need a special library that is hard to install with pip → **conda**.

**Other ways you may hear about** (not needed for this guide): *pip without an environment* (avoid it: it mixes all projects together), *Poetry* and *Pipenv* (older project tools, similar to uv), *pyenv* (only installs Python versions), *Docker* (packs a whole system, for advanced use).

**How to name projects and environments**

| Rule | Good | Bad |
| --- | --- | --- |
| Lowercase, no spaces | `my_first_project` | `My First Project` |
| Use `_` or `-` between words | `image-classifier` | `image classifier` |
| Name says what it is for | `cat_dog_classifier` | `test2`, `new`, `aaa` |
| Add the Python version only if you keep several | `nlp-py311` | `env1` |

- **venv and uv:** always call the environment folder **`.venv`** (with the dot). The project folder name already tells you what it is, VS Code finds `.venv` automatically, and Git can ignore it easily.
- **conda:** name the environment the **same as the project folder**, e.g. folder `my_first_project` → environment `my_first_project`. Then you always know which environment belongs to which project.

In Step 8 every option uses the same example: a project called **`my_first_project`** with the libraries **numpy, pandas and matplotlib**. Follow **only one** of 8A, 8B or 8C.

## Step 8A: Your first project with venv

**1. Create the project folder**

```bash
cd ~
mkdir my_first_project
cd my_first_project
```

(`cd ~` goes to your home folder: `C:\Users\<you>` on Windows.)

**2. Create the environment** (named `.venv`)

```powershell
# Windows
python -m venv .venv
```

```bash
# macOS / Ubuntu
python3 -m venv .venv
```

**3. Activate it** (do this every time you open a new terminal for this project)

```powershell
# Windows
.venv\Scripts\activate
```

```bash
# macOS / Ubuntu
source .venv/bin/activate
```

Your prompt now starts with `(.venv)`. That means the environment is on.

**4. Check you are using the environment's Python** (same on all systems)

```bash
python -c "import sys; print(sys.executable)"
```

The path must end in `my_first_project/.venv/...`. If it does not, activation did not work (see Common problems).

**5. Install libraries**

```bash
python -m pip install --upgrade pip
pip install numpy pandas matplotlib
pip list
```

**6. Save the list of libraries** (so you or others can rebuild the environment)

```bash
pip freeze > requirements.txt
```

**7. Test it**

```bash
python -c "import numpy, pandas, matplotlib; print('All libraries work!')"
```

**8. Leave the environment**

```bash
deactivate
```

**Later: useful tasks**

| Task | Command |
| --- | --- |
| Add one more library | `pip install scikit-learn` |
| Remove a library | `pip uninstall scikit-learn` |
| Rebuild on a new computer (after creating and activating `.venv`) | `pip install -r requirements.txt` |
| Delete the environment | Windows: `Remove-Item -Recurse -Force .venv`; macOS/Ubuntu: `rm -rf .venv` |

## Step 8B: Your first project with uv

uv commands are the same on Windows, macOS and Ubuntu. Only activation differs.

**1. Create the project folder**

```bash
cd ~
mkdir my_first_project
cd my_first_project
```

**2. Start the project and create the environment** (named `.venv`)

```bash
uv init --bare
uv venv --python 3.12
```

- `uv init --bare` creates only `pyproject.toml`, the file that lists your libraries. (Plain `uv init` also adds example files you may not want.)
- `uv venv --python 3.12` creates `.venv`. If Python 3.12 is not on your computer, uv downloads it for you.

**3. Install libraries**

```bash
uv add numpy pandas matplotlib
```

`uv add` installs the libraries **and** writes them into `pyproject.toml` and `uv.lock` automatically. No separate "save the list" step is needed.

**4. Run code – two ways**

*Way 1, no activation needed (recommended):*

```bash
uv run python -c "import numpy, pandas, matplotlib; print('All libraries work!')"
```

*Way 2, activate like venv:*

```powershell
# Windows
.venv\Scripts\activate
```

```bash
# macOS / Ubuntu
source .venv/bin/activate
```

Your prompt starts with `(my_first_project)` or `(.venv)`. Leave with `deactivate`.

**Later: useful tasks**

| Task | Command |
| --- | --- |
| Add one more library | `uv add scikit-learn` |
| Remove a library | `uv remove scikit-learn` |
| See installed libraries | `uv pip list` |
| Run a script | `uv run python train.py` |
| Rebuild on a new computer (inside the project folder) | `uv sync` |
| Install from someone's `requirements.txt` | `uv add -r requirements.txt` |
| Make a `requirements.txt` for people who use pip | `uv export --format requirements-txt -o requirements.txt` |
| Install another Python version | `uv python install 3.11` |
| Delete the environment | Windows: `Remove-Item -Recurse -Force .venv`; macOS/Ubuntu: `rm -rf .venv` |

## Step 8C: Your first project with conda

conda commands are the same on all systems. On Windows, use **Miniforge Prompt**, or PowerShell after `conda init powershell` (Step 4).

**1. Create the project folder**

```bash
cd ~
mkdir my_first_project
cd my_first_project
```

**2. Create the environment with a name and a Python version**

```bash
conda create -n my_first_project python=3.11 -y
```

`-n` gives the name. The environment is stored in conda's own folder, not in your project, so you can use it from any folder by name.

**3. Activate it** (every time you open a new terminal for this project)

```bash
conda activate my_first_project
```

Your prompt now starts with `(my_first_project)`.

**4. Check you are using the environment's Python**

```bash
python -c "import sys; print(sys.executable)"
```

The path must contain `envs/my_first_project` (Windows: `envs\my_first_project`).

**5. Install libraries**

```bash
conda install numpy pandas matplotlib -y
```

If a library is not available in conda, install it with pip **inside the active environment**: `pip install <library>`. Install with conda first, then pip, never the other way round.

**6. Save the environment to a file**

```bash
conda env export --from-history > environment.yml
```

`--from-history` saves only the libraries you asked for, so the file also works on other systems.

**7. Test it**

```bash
python -c "import numpy, pandas, matplotlib; print('All libraries work!')"
```

**8. Leave the environment**

```bash
conda deactivate
```

**Later: useful tasks**

| Task | Command |
| --- | --- |
| See all your environments | `conda env list` (the active one has a `*`) |
| See installed libraries | `conda list` |
| Add one more library | `conda install scikit-learn -y` |
| Remove a library | `conda remove scikit-learn -y` |
| Rebuild on a new computer | `conda env create -f environment.yml` |
| Rename an environment | `conda rename -n old_name new_name` |
| Delete the environment | `conda deactivate`, then `conda env remove -n my_first_project` |
| Free disk space (cache) | `conda clean --all -y` |

## Step 9: Use your environment in VS Code and Jupyter

**Open the project**

1. In the terminal, inside `my_first_project`, type `code .` (the dot means "this folder").
2. Press `Ctrl + Shift + P` (macOS: `Cmd + Shift + P`) and choose **Python: Select Interpreter**.
3. Pick your environment:
   - venv / uv: `.venv` (marked "Recommended")
   - conda: `my_first_project`
4. **File → Save Workspace As...** to reopen the whole project in one click next time.

The bottom-right corner of VS Code now shows your environment's Python. New terminals in VS Code activate it automatically.

**Run your first script.** Create a file `hello.py`:

```python
import numpy as np
import pandas as pd

data = pd.DataFrame({"x": np.arange(5), "y": np.arange(5) ** 2})
print(data)
print("My environment works!")
```

Click the ▶ **Run** button at the top right.

**Jupyter notebooks** need one extra library in the environment:

| venv (activated) | uv | conda (activated) |
| --- | --- | --- |
| `pip install ipykernel` | `uv add ipykernel` | `conda install ipykernel -y` |

Then create a file `test.ipynb`, click **Select Kernel** (top right) → **Python Environments** → choose your environment, and run a cell.

## Step 10: Final check

Open a **new** terminal, go to your project and activate the environment (Step 8). Then run:

```bash
git --version
code --version
python --version
python -c "import sys; print(sys.executable)"
python -c "import numpy, pandas, matplotlib; print('All libraries work!')"
```

(With uv you can skip activation and put `uv run` in front of the `python` lines.)

**You are ready when:**

- [ ] Git, VS Code and Python print a version
- [ ] `git config --global --list` shows my name and email
- [ ] My project `my_first_project` has its own environment (`.venv` or conda `my_first_project`)
- [ ] The Python path points inside that environment
- [ ] "All libraries work!" is printed
- [ ] My library list is saved (`requirements.txt`, `pyproject.toml` or `environment.yml`)
- [ ] VS Code shows my environment in the bottom-right corner and `hello.py` runs

## Cheat sheet: the same task in venv, uv and conda

Keep this table open while you work. `<name>` is your project or environment name.

| Task | venv | uv | conda |
| --- | --- | --- | --- |
| Create environment | `python -m venv .venv` | `uv init --bare` then `uv venv` | `conda create -n <name> python=3.11 -y` |
| Activate (Windows) | `.venv\Scripts\activate` | `.venv\Scripts\activate` (or use `uv run`) | `conda activate <name>` |
| Activate (macOS/Ubuntu) | `source .venv/bin/activate` | `source .venv/bin/activate` (or use `uv run`) | `conda activate <name>` |
| Install a library | `pip install numpy` | `uv add numpy` | `conda install numpy -y` |
| Remove a library | `pip uninstall numpy` | `uv remove numpy` | `conda remove numpy -y` |
| List libraries | `pip list` | `uv pip list` | `conda list` |
| Save library list | `pip freeze > requirements.txt` | automatic (`pyproject.toml`, `uv.lock`) | `conda env export --from-history > environment.yml` |
| Rebuild from list | `pip install -r requirements.txt` | `uv sync` | `conda env create -f environment.yml` |
| Run a script | `python app.py` | `uv run python app.py` | `python app.py` |
| List environments | (one per project folder) | (one per project folder) | `conda env list` |
| Leave | `deactivate` | `deactivate` | `conda deactivate` |
| Delete environment | delete the `.venv` folder | delete the `.venv` folder | `conda env remove -n <name>` |

On macOS/Ubuntu, use `python3` instead of `python` before an environment is active.

## Common problems and fixes

| Problem | System | Fix |
| --- | --- | --- |
| `command not found` / "not recognized" right after installing | All | Close the terminal and open a new one. On Windows, restart the computer if it still fails. |
| `python` opens the Microsoft Store | Windows | Settings → Apps → Advanced app settings → **App execution aliases** → turn off `python.exe` and `python3.exe`. Install Python (Step 4). |
| `running scripts is disabled on this system` when activating `.venv` | Windows | Run once in PowerShell: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, answer `Y`, then activate again. |
| `python` not found, but `python3` works | macOS, Ubuntu | Normal. Use `python3` outside an environment. Inside an active environment, `python` works. |
| `externally-managed-environment` when using `pip install` | macOS, Ubuntu | You are installing into the system Python. Activate your environment first (Step 8). |
| `ModuleNotFoundError: No module named 'numpy'` | All | The library is in another environment, or none is active. Activate the right one (check with `python -c "import sys; print(sys.executable)"`) and install it there. In VS Code, re-check **Python: Select Interpreter**. |
| `conda` not found | Windows | Open **Miniforge Prompt** and run `conda init powershell`, then open a new PowerShell. |
| `conda` not found | macOS, Ubuntu | Run `conda init "$(basename "$SHELL")"` (macOS) or `~/miniforge3/bin/conda init bash` (Ubuntu), then open a new terminal. |
| `conda activate` says "Run 'conda init' before 'conda activate'" | All | Run `conda init` for your shell (row above), then open a new terminal. |
| `brew` not found after installing Homebrew | macOS | Run the two "Next steps" commands Homebrew printed at the end of the install. |
| `code` not found | macOS | In VS Code: `Cmd + Shift + P` → **Shell Command: Install 'code' command in PATH**. |
| VS Code does not show my environment | All | `Ctrl/Cmd + Shift + P` → **Python: Select Interpreter** → **Enter interpreter path** → choose `.venv/Scripts/python.exe` (Windows) or `.venv/bin/python` (macOS/Ubuntu). |
| Password shows nothing while typing | macOS, Ubuntu | Normal. Type it and press Enter. |

**Golden rules for beginners**

- One project = one folder = one environment.
- Never `pip install` without an active environment.
- Always check which Python you are using: `python -c "import sys; print(sys.executable)"`.
- Save your library list (`requirements.txt`, `pyproject.toml` or `environment.yml`) and keep it with your code.
- Do not put the environment folder (`.venv`) in Git or share it; share the library list instead.
- Keep folder and file names without spaces.
- Run system updates once a month.
