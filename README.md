# GazuRemote

A lightweight remote client for [Kitsu / Zou](https://www.cg-wire.com/kitsu) production tracking.  
Designed for artists working **outside the studio** over a VPN connection.

## What it does

- Authenticates against the Kitsu/Zou API over VPN
- Displays your assigned tasks (my tasks view)
- Lets you add comments / feedback directly to Kitsu
- Allows publishing preview files to Kitsu tasks
- Validates local mount point against the studio's project structure
- Browses local task folders (directory tree + file list)
- Opens DCC files directly from the file browser (Fusion supported)

## DCC Launcher

GazuRemote supports opening DCC files directly from the task file browser by double-clicking a file.

| DCC | Extensions | Status |
|---|---|---|
| **Fusion** | `.comp` | ✅ Implemented – `dcc/Fusion/open_fusion.cmd` |
| **Nuke** | `.nk` | ✅ Implemented – `dcc/Nuke/open_nuke.cmd` |
| Houdini | `.hip`, `.hiplc`, `.hipnc` | 🔲 Not implemented |

The DCC executable paths are configurable via **Settings** (gear icon in the main window).  
DCC processes are launched in the background (no separate console window).

---

## What it does NOT do

- Initialize projects
- Modify the project file structure

---

## Requirements

| Requirement | Notes |
|---|---|
| **VPN connection** | The user is responsible for establishing the VPN tunnel to the studio network |
| **Windows 10/11** | 64-bit. Python 3.12 is bundled – no separate install needed |
| **Local mount point** | The project folder must be synced / mapped on the client machine |

---

## Installation

### 0. Install Git for Windows

Git is required to clone and update the repository.  
Download and install it from: https://git-scm.com/download/win

> ⚠️ **Important:**
> 
> Install GazuRemote in a folder where you have full read/write access e.g. `C:\GazuRemote`
> 
> **Do not install** under `C:\Program Files\`

### 1. Clone the repository

Navigate to the folder where you want to install GazuRemote, then clone:

```cmd
cd %USERPROFILE%\Downloads
git clone https://github.com/nagyg/GazuRemote.git
```

### 2. Enter the folder

```cmd
cd GazuRemote
```

### 3. Run the installer

```cmd
install.cmd
```

The script will:
- Extract the bundled `Python312.zip` (Python 3.12.10 embeddable + pip)
- Install desktop UI dependencies (`PySide6`) from `requirements.txt`
- Install pipeline tool dependencies (`numpy`, `opencv-python-headless`, `pillow`, `imageio-ffmpeg`, `scipy`) from
  `requirements_tools.txt`, so pipeline scripts (e.g. the project's Claude tools) run with this Python. Versions
  follow the studio ComfyUI embedded Python.
- Record the install location in the user environment variable `GAZUREMOTE_DIR` (pipeline tools find GazuRemote
  and its Python through it, wherever it was cloned; run `install.cmd` again after moving the folder, and restart
  open apps so they see the new value)
- Extract the bundled `Python312\Gazu.zip` → `Python312\Gazu\` (Kitsu API stack: `gazu`, `requests`, `socketio`, `pywin32`, etc.)

No separate Python installation required.

---

## Running

Double-click **`GazuRemote.exe`** or run from the command line:

```cmd
GazuRemote.exe
```

> **Debug / console output:** use `GazuRemote.cmd` instead — it runs the app via Python directly and keeps the console window open.

---

## Updating

Double-click **`update.cmd`** or run from the command line:

```cmd
update.cmd
```

This will pull the latest `master` branch from GitHub.  
Afterwards run `install.cmd` if dependencies changed.

> **Note:** `update.cmd` requires a `git clone` installation. If you downloaded GazuRemote as a ZIP, the script will guide you through migrating to a proper clone.

### Fusion context import errors

Launch Fusion from GazuRemote so that `open_fusion.cmd` sets the Gazu paths.
The bundled embedded Python (`Python312\python312._pth`) ignores `PYTHONPATH` by
design. `install.cmd` copies `sitecustomize.py` into `Python312\Lib\site-packages`
on every run, which restores `PYTHONPATH` at interpreter startup so Fusion can find
`gazu_api` / `gazu_tools`. If this file is missing or out of date (e.g. an old
install that was never re-run), Fusion-side Gazu imports (`Reload Context`,
`Update Filename`, `Save Comp Version Up`) fail with `ModuleNotFoundError` even
though `PYTHONPATH` looks correct in the console log. Fix: close Fusion, run
`install.cmd` again, then relaunch Fusion from GazuRemote.

If Reload Context reports `Gazu API import failed`, the message includes the actual
missing module or import error. Check Fusion's console for the traceback, Python
version and module search paths (`sys.path` should contain the `GAZULIB` folders). If a dependency is missing, close Fusion, run
`install.cmd`, then relaunch Fusion from GazuRemote. If `gazu_api` itself is missing,
verify that `Python312\Gazu\scripts\gazu_api.py` exists and update the installation.
Cached context remains visible when an import fails; it is not a successful API refresh.

---

## Configuration

GazuRemote stores its configuration in `%USERPROFILE%\GazuRemote\user_config.json`.

⚠️ **Never commit this file** – it contains your credentials in plaintext.

### Mount Point Setup

| Field | Description |
|---|---|
| **Remote Mount Point** | Read from the Kitsu database (set by the project Admin). **Not editable.** |
| **Local Mount Point** | The root folder on your machine where the project is mapped (e.g. `Z:\Projects`). |

The local mount point must match the remote mount point's **folder structure**.  
Syncing the project files is the **user's responsibility** (e.g. using `rsync`, `rclone`, or a VPN-mapped network drive).

---

## Architecture

```
GazuRemote/
├── __main__.py                  # Entry point
├── GazuRemote.exe               # Main launcher (no console)
├── GazuRemote.cmd               # Debug launcher (console output)
├── install.cmd                  # First-time setup
├── update.cmd                   # git pull latest master (with ZIP-install guard)
├── Python312.zip                # Bundled Python 3.12.10 embeddable + pip
├── requirements.txt             # PySide6 only (Kitsu API stack bundled separately)
├── requirements_dcc.txt         # Gazu only for DCC
├── images/                      # App icons and logo
├── Python312/                   # Extracted at install time (gitignored)
│   ├── python.exe               # Python 3.12.10
│   ├── Lib/site-packages/       # PySide6 and other desktop deps
│   └── Gazu/                    # Extracted at install time (gitignored)
│       ├── Lib/                 # gazu, requests, certifi, socketio, pywin32, etc.
│       └── scripts/             # gazu_api.py
├── login/
│   ├── login_view.py            # Authentication + mount point validation
│   └── login_window.ui
├── main/
│   ├── main_view.py             # Main window (task list + Settings button)
│   ├── main_window.ui
│   ├── remote_tasks_widget.py   # 4-panel task tree, dir browser, file list, thumbnail
│   ├── dcc_launcher.py          # DCC launch dispatcher (.comp → Fusion, .nk → Nuke)
│   ├── app_settings_dialog.py   # Fusion path + Nuke Root Path settings
│   ├── publisher_dialog.py      # Publish dialog
│   └── publisher_dialog.ui
├── dcc/
│   ├── Fusion/
│   │   ├── open_fusion.cmd      # Fusion environment setup + launch
│   │   ├── Plugins/             # Studio Fusion plugins – gitignored, copy here locally
│   │   ├── Reactor/             # Fusion Reactor package manager
│   │   └── Gazu/                # Fusion site (plugins, scripts, profiles)
│   └── Nuke/
│       ├── open_nuke.cmd        # Nuke environment setup + launch
│       ├── Plugins/             # Studio Nuke plugins – gitignored, copy here locally
│       │                        # Each subfolder is auto-added to NUKE_PATH at launch
│       └── Gazu/                # Nuke site (menu.py + gazu_nuke.py)
└── services/
    ├── gazu_api.py              # Kitsu/Zou API wrapper
    ├── config_service.py        # Config & credentials
    └── ui_utils.py              # UI helpers & logging
```

---

## Known issues

### Fusion 21.2.1: Savers and Loaders are not updated

Reported by a user: the Gazu filename update of Savers and Loaders does not work in Fusion Studio 21.2.1.
The user went back to 21.2. The cause is unknown and the problem has not been reproduced yet.

- **Affected code:** `dcc/Fusion/Gazu/Python/gazu_tools/filename_utils.py`, used by `Update All FileName`,
  `Update Filename` and `Save Comp Version Up`. The studio Fusion setup uses the same logic.
- **Workaround:** stay on Fusion 21.2, do not install 21.2.1.
- **Known so far:** the 21.2.1 release notes only mention "multiple scripting improvements". The scripting
  reference shipped with 21.2.1 still documents `GetToolList`, `GetInput`, `SetInput` and the `Clip` input.
- **To investigate:** in 21.2.1, open a copy of a comp, run `Gazu > Update All FileName` and save the full
  text of the Fusion Console.

---

## License

Internal studio tool. All rights reserved.
