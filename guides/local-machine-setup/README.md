# Local Computer Setup Guide

A practical, beginner-friendly path from a new computer to a working Python project. Written for Windows 10/11, macOS, and Ubuntu desktop.

## 1. What this guide is for

This guide helps the user go from a brand-new (or freshly reset) computer to a working Python project, with the right tools installed and one environment created and tested.

It covers, in order: account and safety basics, checking and installing tools, configuring Git and VS Code, creating a Python environment with **venv**, **uv**, or **conda**, and a final check that everything works.

It does **not** cover:

- connecting to or administering a remote/shared server (SSH setup, GPU drivers, server accounts) — that belongs in a separate, server-focused guide;
- any specific lab, university, or organization's internal systems;
- advanced topics such as Docker, CI/CD, or deploying code to production.

Three ideas make everything else easier:

1. **Tools first.** A few programs are needed on every computer: Git, VS Code, Python, and a tool to manage environments (venv, uv, or conda).
2. **Check before you install.** The computer may already have some of them. Step 5 shows how to check each one, so only the missing tools get installed.
3. **One environment per project.** An environment is a private box of Python libraries for one project. If one project needs an old version of a library, other projects are not affected.

| Step | What it covers | Time |
| --- | --- | --- |
| 2 | Local computer vs. remote server | 2 min |
| 3 | Safety and account preparation | 10 min |
| 4 | Open the correct terminal | 2 min |
| 5 | Check what is already installed | 5 min |
| 6 | Install missing tools | 20 min |
| 7 | Configure Git | 5 min |
| 8 | Create a project folder | 2 min |
| 9 | Choose an environment method | 5 min |
| 10 | Install and verify packages | 10 min |
| 11 | Configure VS Code and Jupyter | 5 min |
| 12 | Final system check | 5 min |

**How to read the commands.** Run only the block for the system in use. Text in angle brackets, like `<YOUR_NAME>`, is a placeholder: replace it with the real value, without the brackets. Where Windows, macOS, and Ubuntu need different commands, they are shown as separate blocks or table columns — run only the one that matches.

## 2. Local computer vs. remote server

Two different kinds of machine come up constantly in setup guides like this one, and it helps to be clear about which is which before installing anything:

- **Local computer** — the PC or laptop in front of the user. This is where tools get installed in this guide, and where VS Code, a terminal, and an SSH client (if needed later) run. Its prompt typically looks like `C:\Users\...>` (Windows) or `user@laptop:~$` (macOS/Ubuntu).
- **Remote server** — a separate machine (often shared, often running Linux, sometimes with a GPU) that the user connects to *from* the local computer over SSH, usually to run heavier jobs. Its prompt typically looks like `user@server:~$`, which should stay visibly different from the local prompt so it is obvious which machine a command runs on.

This guide covers the **local computer only**. Everything through "Final system check" below works entirely on the user's own machine — no server, account, or network connection is required. Connecting to and working on a remote server is a separate topic with its own guide.

## 3. Safety and account preparation

The first account created during setup is the normal account, and on a personal computer it is also an administrator account. That is expected and fine for a personal machine.

Choose a short username with no spaces (for example `jsmith` or `student1`), because it becomes part of the folder path, and spaces break many tools.

| Task | Windows 10/11 | macOS | Ubuntu |
| --- | --- | --- | --- |
| See the current username | `whoami` | `whoami` | `whoami` |
| Home folder | `C:\Users\<YOUR_USERNAME>` | `/Users/<YOUR_USERNAME>` | `/home/<YOUR_USERNAME>` |
| Check admin status | Settings → Accounts → Your info shows "Administrator" | System Settings → Users & Groups shows "Admin" | `groups` shows `sudo` |
| Change password | Settings → Accounts → Sign-in options | System Settings → Users & Groups → account name | `passwd` |

**Good first settings**

- Set a strong password or PIN, and turn on disk encryption (Windows: BitLocker or Device encryption; macOS: FileVault; Ubuntu: usually chosen during install).
- **Windows only:** show file extensions, so files like `.py` and `.txt` are visible. File Explorer → **View → Show → File name extensions**.
- **macOS only:** show hidden files in Finder with `Cmd + Shift + .` (useful for seeing files like `.venv` and `.gitignore`).
- Run the operating system's update check once before continuing (Settings → Windows Update / System Settings → Software Update / `sudo apt update && sudo apt upgrade -y` on Ubuntu). Restart if asked.

Admin rights are needed to install software later in this guide. On Windows, a pop-up asks "Do you want to allow this app to make changes?". On macOS and Ubuntu, a password is typed after `sudo`. Nothing appears on screen while typing a password in a terminal — that is normal, not a bug.

## 4. Open the correct terminal

| System | How to open it |
| --- | --- |
| Windows | Start menu → type "PowerShell" |
| macOS | `Cmd + Space` → type "Terminal" |
| Ubuntu | `Ctrl + Alt + T` |

Type or paste one line, press Enter, and wait for the prompt to return before running the next line.

## 5. Check what is already installed

Before installing anything, check what the computer already has. A version number printed means the tool is installed; "not found" or "not recognized" means it is missing.

| Tool | What it is for | Check command | Installed looks like |
| --- | --- | --- | --- |
| Git | Saves versions of code | `git --version` | `git version 2.47.1` |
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

Write down which tools say **MISSING**. Only those get installed in Step 6.

**Two traps for beginners**

- **Windows:** `python` may say OK but open the **Microsoft Store** instead of printing a version. That is a shortcut, not real Python — treat Python as missing and install it in Step 6.
- **macOS / Ubuntu:** Python is often already there, but it belongs to the system. Do not install libraries into it with `pip install`; always use an environment (Step 9).

## 6. Install missing tools

Run only the lines for tools that said **MISSING** in Step 5. Skip any tool that is already installed.

**First, make sure the package manager works:**

| System | Package manager | Setup |
| --- | --- | --- |
| Windows | `winget` (usually built in) | `winget --version`. If missing, install **App Installer** from the Microsoft Store. |
| macOS | Homebrew (`brew`) | `xcode-select --install` then `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`, then `brew --version`. Homebrew prints two "Next steps" commands at the end — run both to add `brew` to the PATH. |
| Ubuntu | `apt` (built in) | `sudo apt update && sudo apt upgrade -y` then `sudo apt install -y curl wget build-essential`. |

**Then install the missing tools:**

| Tool | Windows (PowerShell) | macOS (Terminal) | Ubuntu (Terminal) |
| --- | --- | --- | --- |
| Git | `winget install -e --id Git.Git` | `brew install git` | `sudo apt install -y git` |
| VS Code | `winget install -e --id Microsoft.VisualStudioCode` | `brew install --cask visual-studio-code` | `sudo snap install code --classic` |
| Python | `winget install -e --id Python.Python.3.12` | `brew install python@3.12` | `sudo apt install -y python3 python3-pip python3-venv` |
| uv | `winget install -e --id astral-sh.uv` | `brew install uv` | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| conda (Miniforge) | `winget install -e --id CondaForge.Miniforge3` | `brew install --cask miniforge` | see below |

```bash
# Ubuntu: install Miniforge (conda)
wget https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh -b -p ~/miniforge3
~/miniforge3/bin/conda init bash
rm Miniforge3-Linux-x86_64.sh
```

**After installing: close the terminal and open a new one.** New programs are only found in a new terminal. Then re-run the Step 5 check; everything just installed should now say OK.

**Extra one-time setup for conda**

- **Windows:** open **Miniforge Prompt** from the Start menu and run `conda init powershell`. This makes conda also work in PowerShell.
- **macOS:** run `conda init "$(basename "$SHELL")"`.
- **Ubuntu:** already done by the install block above.
- To stop `(base)` appearing in every terminal: `conda config --set auto_activate_base false`.

**Is every tool required?** Git, VS Code, and Python: yes. For environments, at least one of venv (included with Python), uv, or conda is needed — Step 9 helps choose. Installing both uv and conda is fine; they do not interfere with each other.

**Why Miniforge and not Anaconda?** Miniforge installs the same `conda`, but uses the free conda-forge channel and avoids Anaconda's license terms for organizations.

## 7. Configure Git

Git needs a name and email once, so every saved change records who made it. Use the same email as the account that will host the code (for example GitHub). These commands are the same on all three systems.

```bash
git config --global user.name "<YOUR_NAME>"
git config --global user.email "<YOUR_EMAIL>"
git config --global init.defaultBranch main
```

Set line endings once (Windows and macOS/Ubuntu save the end of a line differently):

```bash
# Windows
git config --global core.autocrlf true
```

```bash
# macOS and Ubuntu
git config --global core.autocrlf input
```

Check the settings:

```bash
git config --global --list
```

**Hosting the code online (optional).** Create an account with a code-hosting service such as GitHub if one does not exist yet. The first time a project is uploaded with `git push`, a browser window opens asking to sign in — sign in once and Git remembers it.

## 8. Create a project folder

Every project in this guide starts the same way:

```bash
cd ~
mkdir my_first_project
cd my_first_project
```

(`cd ~` goes to the home folder: `C:\Users\<YOUR_USERNAME>` on Windows, `/Users/<YOUR_USERNAME>` on macOS, `/home/<YOUR_USERNAME>` on Ubuntu.)

The rest of this guide uses the example project name **`my_first_project`** with the libraries **numpy, pandas, and matplotlib**. Replace the name with a real project name when following along for an actual project.

## 9. Choose an environment method

All three tools do the same main job: give each project its own Python and libraries, so projects do not interfere with each other. Pick **one** to start — the others can be learned later. Follow only one of 9A, 9B, or 9C below, then continue with the matching part of Step 10.

|  | venv | uv | conda |
| --- | --- | --- | --- |
| Comes with | Python (nothing extra) | Install uv | Install Miniforge |
| Speed | Normal | Very fast | Slower |
| Where the environment lives | Folder `.venv` inside the project | Folder `.venv` inside the project | A central folder, used by name from anywhere |
| Choosing the Python version | Uses the Python already installed | Any version (`uv venv --python 3.11`) | Any version (`python=3.11`) |
| Library list file | `requirements.txt` | `pyproject.toml` + `uv.lock` | `environment.yml` |
| Best for | Learning the basics | Most new projects | Data science or packages that are hard to install with pip (e.g. CUDA, GDAL) |

**Not sure? Use this rule:**

- Learning Python for the first time → **venv**.
- Want a modern, fast setup for new projects → **uv**.
- A course, lab, or tutorial already uses `conda`, or a library is hard to install with pip → **conda**.

**Other tools sometimes mentioned (not needed for this guide):** plain `pip` without an environment (avoid — it mixes all projects together); Poetry and Pipenv (older tools, similar role to uv); pyenv (only installs Python versions, not libraries); Docker (packs a whole system, for advanced use).

**Naming environments and projects**

| Rule | Good | Avoid |
| --- | --- | --- |
| Lowercase, no spaces | `my_first_project` | `My First Project` |
| Use `_` or `-` between words | `image-classifier` | `image classifier` |
| Name says what it is for | `cat_dog_classifier` | `test2`, `new`, `aaa` |

- **venv and uv:** always name the environment folder **`.venv`** (with the dot). VS Code finds it automatically, and it is easy to exclude from Git.
- **conda:** name the environment the same as the project folder, e.g. folder `my_first_project` → environment `my_first_project`, so it is always clear which environment belongs to which project.

### 9A. venv

```powershell
# Windows: create
python -m venv .venv
```

```bash
# macOS / Ubuntu: create
python3 -m venv .venv
```

```powershell
# Windows: activate (every new terminal, inside the project folder)
.venv\Scripts\activate
```

```bash
# macOS / Ubuntu: activate (every new terminal, inside the project folder)
source .venv/bin/activate
```

The prompt now starts with `(.venv)` — the environment is active.

### 9B. uv

uv commands are the same on Windows, macOS, and Ubuntu.

```bash
uv init --bare --python 3.12
uv venv --python 3.12
```

- `uv init --bare --python 3.12` creates only `pyproject.toml`, records the same Python version used for the environment, and avoids adding example files (plain `uv init` adds files that may not be wanted).
- `uv venv --python 3.12` creates `.venv`. If that Python version is not already installed, uv downloads it automatically.

Activation is optional with uv (see Step 10B), but works the same as venv if preferred:

```powershell
# Windows
.venv\Scripts\activate
```

```bash
# macOS / Ubuntu
source .venv/bin/activate
```

### 9C. conda

conda commands are the same on all systems. On Windows, use **Miniforge Prompt**, or PowerShell after `conda init powershell` (Step 6).

```bash
conda create -n my_first_project python=3.11 -y
```

`-n` sets the name. The environment lives in conda's own folder, not inside the project, so it can be used from any folder by name.

```bash
conda activate my_first_project
```

The prompt now starts with `(my_first_project)`.

## 10. Install and verify packages

Continue with the part below that matches the method chosen in Step 9.

### 10A. venv

```bash
python -m pip install --upgrade pip
pip install numpy pandas matplotlib
pip list
```

Check the right Python is active:

```bash
python -c "import sys; print(sys.executable)"
```

The path must end in `my_first_project/.venv/...` (Windows: `my_first_project\.venv\...`). If it does not, activation did not work — see Step 13.

Test and save the library list:

```bash
python -c "import numpy, pandas, matplotlib; print('All libraries work!')"
pip freeze > requirements.txt
```

Leave the environment when done: `deactivate`.

| Later task | Command |
| --- | --- |
| Add a library | `pip install scikit-learn` |
| Remove a library | `pip uninstall scikit-learn` |
| Rebuild on a new computer (after creating and activating `.venv`) | `pip install -r requirements.txt` |
| Delete the environment | Windows: `Remove-Item -Recurse -Force .venv`; macOS/Ubuntu: `rm -rf .venv` |

### 10B. uv

```bash
uv add numpy pandas matplotlib
```

`uv add` installs the libraries **and** writes them into `pyproject.toml` and `uv.lock` automatically — no separate "save the list" step is needed.

Run code either without activation (recommended):

```bash
uv run python -c "import numpy, pandas, matplotlib; print('All libraries work!')"
```

or after activating like venv (prompt shows `(.venv)` or the project name): `deactivate` to leave.

| Later task | Command |
| --- | --- |
| Add a library | `uv add scikit-learn` |
| Remove a library | `uv remove scikit-learn` |
| See installed libraries | `uv pip list` |
| Run a script | `uv run python train.py` |
| Rebuild on a new computer (inside the project folder) | `uv sync` |
| Install from someone's `requirements.txt` | `uv add -r requirements.txt` |
| Export a `requirements.txt` for pip users | `uv export --format requirements-txt -o requirements.txt` |
| Install another Python version | `uv python install 3.11` |
| Delete the environment | Windows: `Remove-Item -Recurse -Force .venv`; macOS/Ubuntu: `rm -rf .venv` |

### 10C. conda

```bash
conda install numpy pandas matplotlib -y
```

If a library is not available through conda, install it with pip **inside the active environment**: `pip install <library>`. Install with conda first, then pip — never the other way round.

Check the right Python is active:

```bash
python -c "import sys; print(sys.executable)"
```

The path must contain `envs/my_first_project` (Windows: `envs\my_first_project`).

Test and save the environment:

```bash
python -c "import numpy, pandas, matplotlib; print('All libraries work!')"
conda env export --from-history > environment.yml
```

`--from-history` saves only the libraries that were explicitly requested, so the file also works on other systems. Leave the environment when done: `conda deactivate`.

| Later task | Command |
| --- | --- |
| See all environments | `conda env list` (the active one has a `*`) |
| See installed libraries | `conda list` |
| Add a library | `conda install scikit-learn -y` |
| Remove a library | `conda remove scikit-learn -y` |
| Rebuild on a new computer | `conda env create -f environment.yml` |
| Rename an environment | `conda rename -n old_name new_name` |
| Delete the environment | `conda deactivate`, then `conda env remove -n my_first_project` |
| Free disk space (cache) | `conda clean --all -y` |

## 11. Configure VS Code and Jupyter

Install the two extensions needed for Python (same commands on all systems):

```bash
code --install-extension ms-python.python
code --install-extension ms-toolsai.jupyter
```

| Extension | What it does |
| --- | --- |
| Python | Run and debug Python, choose the active environment |
| Jupyter | Open and run `.ipynb` notebooks |

Or by hand: press `Ctrl + Shift + X` (macOS: `Cmd + Shift + X`), search the name, click **Install**.

**macOS:** if `code` says "command not found", open VS Code, press `Cmd + Shift + P`, type **Shell Command: Install 'code' command in PATH**, press Enter, then open a new Terminal.

**Two helpful settings** (`Ctrl + ,` or `Cmd + ,`): search **Auto Save** and choose `afterDelay`; search **Terminal Default Profile** to set VS Code's terminal to PowerShell on Windows, if preferred.

**Open the project and select the environment**

1. In the terminal, inside `my_first_project`, type `code .` (the dot means "this folder").
2. Press `Ctrl + Shift + P` (macOS: `Cmd + Shift + P`) and choose **Python: Select Interpreter**.
3. Pick the environment: venv/uv → `.venv` (marked "Recommended"); conda → `my_first_project`.
4. **File → Save Workspace As...** to reopen the whole project in one click next time.

The bottom-right corner of VS Code now shows the active Python. New terminals opened inside VS Code activate it automatically.

**Run a first script.** Create a file `hello.py`:

```python
import numpy as np
import pandas as pd

data = pd.DataFrame({"x": np.arange(5), "y": np.arange(5) ** 2})
print(data)
print("My environment works!")
```

Click the ▶ **Run** button at the top right.

**Jupyter notebooks** need one extra library:

| venv (activated) | uv | conda (activated) |
| --- | --- | --- |
| `pip install ipykernel` | `uv add ipykernel` | `conda install ipykernel -y` |

Then create a file `test.ipynb`, click **Select Kernel** (top right) → **Python Environments** → choose the environment, and run a cell.

## 12. Final system check

Open a **new** terminal, go to the project folder, and activate the environment (Step 9). Then run:

```bash
git --version
code --version
python --version
python -c "import sys; print(sys.executable)"
python -c "import numpy, pandas, matplotlib; print('All libraries work!')"
```

(With uv, activation can be skipped by putting `uv run` in front of the `python` lines.)

**Ready when:**

- [ ] Git, VS Code, and Python each print a version
- [ ] `git config --global --list` shows the configured name and email
- [ ] The project `my_first_project` has its own environment (`.venv` or conda `my_first_project`)
- [ ] The Python path points inside that environment
- [ ] "All libraries work!" is printed
- [ ] The library list is saved (`requirements.txt`, `pyproject.toml`, or `environment.yml`)
- [ ] VS Code shows the active environment in the bottom-right corner and `hello.py` runs

## 13. Common beginner problems

| Problem | System | Fix |
| --- | --- | --- |
| `command not found` / "not recognized" right after installing | All | Close the terminal and open a new one. On Windows, restart the computer if it still fails. |
| `python` opens the Microsoft Store | Windows | Settings → Apps → Advanced app settings → **App execution aliases** → turn off `python.exe` and `python3.exe`. Install Python (Step 6). |
| `running scripts is disabled on this system` when activating `.venv` | Windows | Run once in PowerShell: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, answer `Y`, then activate again. |
| `python` not found, but `python3` works | macOS, Ubuntu | Normal. Use `python3` outside an environment; inside an active environment, `python` works. |
| `externally-managed-environment` when using `pip install` | macOS, Ubuntu | Installing into the system Python. Activate an environment first (Step 9). |
| `ModuleNotFoundError: No module named 'numpy'` | All | The library is in a different environment, or none is active. Check with `python -c "import sys; print(sys.executable)"`, activate the right one, and install it there. In VS Code, re-check **Python: Select Interpreter**. |
| `conda` not found | Windows | Open **Miniforge Prompt** and run `conda init powershell`, then open a new PowerShell. |
| `conda` not found | macOS, Ubuntu | Run `conda init "$(basename "$SHELL")"` (macOS) or `~/miniforge3/bin/conda init bash` (Ubuntu), then open a new terminal. |
| `conda activate` says "Run 'conda init' before 'conda activate'" | All | Run `conda init` for the shell in use (row above), then open a new terminal. |
| `brew` not found after installing Homebrew | macOS | Run the two "Next steps" commands Homebrew printed at the end of the install. |
| `code` not found | macOS | In VS Code: `Cmd + Shift + P` → **Shell Command: Install 'code' command in PATH**. |
| VS Code does not show the environment | All | `Ctrl/Cmd + Shift + P` → **Python: Select Interpreter** → **Enter interpreter path** → choose `.venv/Scripts/python.exe` (Windows) or `.venv/bin/python` (macOS/Ubuntu). |
| Password shows nothing while typing | macOS, Ubuntu | Normal — type it and press Enter. |

**Golden rules for beginners**

- One project = one folder = one environment.
- Never `pip install` without an active environment.
- Always check which Python is active: `python -c "import sys; print(sys.executable)"`.
- Save the library list (`requirements.txt`, `pyproject.toml`, or `environment.yml`) and keep it with the code.
- Do not put the environment folder (`.venv`) in Git or share it — share the library list instead.
- Keep folder and file names without spaces.
- Run system updates about once a month.

## 14. Command cheat sheet

Keep this table open while working. `<name>` is the project or environment name.

| Task | venv | uv | conda |
| --- | --- | --- | --- |
| Create environment | `python -m venv .venv` | `uv init --bare --python 3.12` then `uv venv --python 3.12` | `conda create -n <name> python=3.11 -y` |
| Activate (Windows) | `.venv\Scripts\activate` | `.venv\Scripts\activate` (or `uv run`) | `conda activate <name>` |
| Activate (macOS/Ubuntu) | `source .venv/bin/activate` | `source .venv/bin/activate` (or `uv run`) | `conda activate <name>` |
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
