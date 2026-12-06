# Shared GPU Server Guide

A short, safe starting point for working on a shared Linux GPU server. Written for beginners who already have an account; written generically, with no specific server, lab, or organization in mind.

## 1. What this guide is for

This guide helps a new user take their first safe steps on a shared Linux GPU server: logging in, checking what is available, creating a Python environment, running a job that keeps going after logging out, and using shared storage without affecting other users.

It does **not** cover:

- creating accounts, resetting passwords, or any other administration task in detail — those are listed separately in Step 11 and belong to an authorized administrator only;
- any specific server, lab, or organization's real addresses, accounts, or hardware;
- destructive operations (deleting accounts or files, changing system-wide software, recovering from physical hardware access).

## 2. Local computer vs. server

- **Local computer** — the user's own PC or laptop. Tools get installed here, and this is where an SSH client runs. Prompt style: `C:\Users\...>` or `user@laptop:~$`.
- **Server** — a separate, usually shared, Linux machine reached over SSH, often with one or more GPUs for heavier jobs. Prompt style: `<SERVER_USER>@<SERVER_ADDRESS>:~$`, which should look clearly different from the local prompt so it is always obvious which machine a command runs on.

Because the server is shared, everything here is written with that in mind: check before acting, prefer read-only commands, and avoid anything that could affect another user's work.

## 3. Safe login example

```bash
ssh <SERVER_USER>@<SERVER_ADDRESS>
```

Replace `<SERVER_USER>` with the account name and `<SERVER_ADDRESS>` with the server's address — both provided by the administrator, never guessed or reused from another system. A graphical SSH client (for example one built into an editor, or a dedicated terminal app) can be used the same way; it just fills in the same two values.

If a temporary password was provided at account setup, change it immediately after the first login:

```bash
passwd
```

**Never use a password that is the same as the username or any ID.** Choose a password that is not guessable from the account name.

## 4. First checks after login

These are all read-only and safe to run on any shared server.

| Check | Command |
| --- | --- |
| Current account | `whoami` |
| Current folder | `pwd` |
| Operating system | `lsb_release -d` |
| CPU cores | `nproc` |
| Memory | `free -h` |
| Disk space | `df -h` |
| Who else is logged in | `who` |

Run them once after logging in to get oriented; none of them change anything on the server.

## 5. Python environment: choose one

As on a local computer, use venv, uv, or conda — never install libraries into the server's system Python. One or more of these tools is often already available on a shared server; check first with `uv --version` or `conda --version` before assuming an install is needed.

| Task | venv | uv | conda |
| --- | --- | --- | --- |
| Create | `python3 -m venv ~/<ENV_NAME>` | `uv venv ~/<ENV_NAME>` | `conda create -n <ENV_NAME> python=3.11 -y` |
| Activate | `source ~/<ENV_NAME>/bin/activate` | `source ~/<ENV_NAME>/bin/activate` | `conda activate <ENV_NAME>` |
| Leave | `deactivate` | `deactivate` | `conda deactivate` |

If `pip install` on the system Python refuses with `externally-managed-environment`, that is expected — it means an environment needs to be created and activated first.

## 6. Install and test basic libraries

```bash
# venv / uv (after activating)
pip install numpy
# or: uv pip install numpy

# conda (after activating)
conda install numpy -y
```

Test the environment is active and working:

```bash
python -c "import sys, numpy; print(sys.executable); print('OK')"
```

The printed path should point inside the environment just created, not at a system Python folder.

## 7. Check GPU availability

```bash
nvidia-smi -L                                              # list GPUs
nvidia-smi                                                  # current usage and running jobs
nvidia-smi --query-gpu=memory.used,memory.total --format=csv,noheader   # memory in use vs. total
```

These are read-only checks. If a GPU already shows high memory use, another user's job is likely running on it — check before starting anything large, and ask before assuming a GPU is free.

## 8. Use tmux for long jobs

A job started directly in an SSH session normally stops the moment that session closes. `tmux` keeps it running.

```bash
tmux new -s <SESSION_NAME>     # start a named session
# run the long job here, e.g. python train.py
# press Ctrl+b then d to detach (the job keeps running)

tmux attach -t <SESSION_NAME>  # reattach later
tmux ls                        # list existing sessions
```

When the job is finished, type `exit` inside the tmux session to close it cleanly.

Use a session name that identifies the job (for example `train-run1`), so it is easy to find again later — including for anyone else who might need to check on it.

## 9. Use shared data storage safely

Shared servers often provide a common folder for datasets, such as `/path/to/shared/data` (the real path is provided by the administrator).

- Treat shared data as **read-only** unless explicitly told otherwise.
- Never delete or rename files in a shared folder — another user's work may depend on them.
- Keep personal files in the home folder (`~`), not in shared folders.
- Check available space before copying large files: `df -h /path/to/shared/data`.
- If unsure whether a file is safe to add, remove, or overwrite, ask the administrator first.

## 10. Rules for everyday users on a shared server

- Change any temporary password immediately, and never reuse the account name or an ID as the password.
- Check GPU and disk usage (Steps 4 and 7) before starting a large job.
- Use `tmux` for anything that takes more than a few minutes, so a dropped connection does not lose the work.
- Do not install or upgrade system-wide software (`sudo apt upgrade`, driver changes) even if the account has permission to — this can disrupt other users' running jobs.
- Do not stop or modify another user's process.
- Report problems (full disk, unresponsive GPU, login issues) to the administrator instead of trying destructive fixes.

## 11. Admin-only tasks (clearly separated)

The tasks below must only be performed by an authorized administrator, using their own organization's secure procedure. They are described here at a conceptual level only — no real commands, IDs, or passwords:

- **Creating a new account** for a user, with a placeholder identifier such as `<STUDENT_ID>` and a temporary password such as `<NEW_PASSWORD>` that the user is required to change at first login. The temporary password must never equal the username or ID.
- **Granting or removing elevated (sudo) access**, decided case by case, not given by default.
- **Installing or updating system-wide software**, including GPU drivers — planned around other users' running jobs, never done while a job is active.
- **Resetting a lost password or recovering an account** — this requires direct administrator access and organization-specific procedures; it is intentionally not detailed here.

A regular user should never need to run any command from this section.

## 12. Troubleshooting and final checklist

| Problem | Likely cause | What to do |
| --- | --- | --- |
| `Permission denied` on login | Wrong username, address, or password | Double-check the values given by the administrator; do not guess |
| `externally-managed-environment` when using `pip install` | Installing into the system Python | Create and activate an environment first (Step 5) |
| `command not found` for `uv` or `conda` | Not installed, or not yet available in this shell | Check with `uv --version` / `conda --version`; ask the administrator if it should already be available |
| A GPU shows no free memory | Another job is using it | Check with `nvidia-smi` (Step 7) before starting a new job; ask before assuming a GPU is idle |
| SSH session closes and the job stops | No `tmux` session was used | Restart the job inside `tmux` (Step 8) |
| Shared folder looks empty or inaccessible | Permissions are set by the administrator | Ask the administrator rather than changing permissions |

**Ready when:**

- [ ] Logged in successfully and changed any temporary password
- [ ] Ran the first checks (Step 4) and knows the basics of the server
- [ ] Created and activated one environment (venv, uv, or conda)
- [ ] Installed and tested a library in that environment
- [ ] Checked GPU availability before starting a job
- [ ] Knows how to start, detach, and reattach a `tmux` session
- [ ] Knows which folder is shared data (read-only) and which is personal (home folder)
