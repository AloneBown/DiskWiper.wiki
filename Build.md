# Build

DiskWiper is built into a standalone folder with [Nuitka](https://nuitka.net). Releases are built by GitHub Actions (see [Code signing policy](Code-Signing-Policy)); this page describes a local build.

## Requirements

* Windows 10/11, 64-bit
* Python 3.12 (python.org installer, with "Add to PATH")
* A C compiler: Visual Studio Build Tools (workload "Desktop development with C++") or MinGW64. Nuitka can download MinGW64 itself when you pass `--mingw64`.
* Git

## Prepare the sources

```
git clone https://github.com/AloneBown/DiskWiper.git
cd DiskWiper
python -m venv .venv
.venv\Scripts\activate
pip install nuitka zstandard ordered-set customtkinter pillow qrcode certifi
```

The repository must contain these files next to `main.py`:

| Path | Purpose |
|---|---|
| `icon.ico` | window and exe icon |
| `smart_db.json` | vendor SMART attribute database |
| `smartctl/` | `smartctl.exe`, `drivedb.h` and smartmontools `COPYING` (GPL) |

Run from source for a quick check (needs an administrator console for SMART and raw disk access):

```
python main.py
```

## Build

One line. In PowerShell `^` does not continue a line, so do not split it; in `cmd` you can.

```
python -m nuitka --standalone --assume-yes-for-downloads --enable-plugin=tk-inter --include-package=customtkinter --include-package-data=customtkinter --include-package-data=certifi --windows-console-mode=disable --windows-uac-admin --windows-icon-from-ico=icon.ico --include-data-files=icon.ico=icon.ico --include-data-files=smart_db.json=smart_db.json --include-data-dir=smartctl=smartctl --include-data-files=smartctl/smartctl.exe=smartctl/smartctl.exe --output-filename=DiskWiper.exe --output-dir=build main.py
```

Add `--mingw64` if no compiler is installed. The first build takes several minutes, later ones are faster.

What the flags do:

| Flag | Why |
|---|---|
| `--standalone` | folder with the exe and its dependencies; `--onefile` is not used because it triggers antivirus heuristics |
| `--enable-plugin=tk-inter` | Tk/Tcl runtime |
| `--include-package=customtkinter`, `--include-package-data=customtkinter` | the GUI library with its themes and fonts |
| `--windows-uac-admin` | the exe asks for administrator rights |
| `--windows-console-mode=disable` | no console window |
| `--include-data-files`, `--include-data-dir` | icon, SMART database and bundled smartctl. `smartctl.exe` must be listed with `--include-data-files`: `--include-data-dir` skips executables and DLLs |

## Result

The build is in `build\main.dist\`. Run `build\main.dist\DiskWiper.exe` to test it on a real machine, then pack the folder:

```
powershell Compress-Archive -Path build\main.dist\* -DestinationPath DiskWiper.zip
```

Ship the whole folder, the exe does not work without the files next to it.

## Troubleshooting

* **SMART over USB does nothing in the build** - check that `smartctl\smartctl.exe` exists inside the built folder. Nuitka's `--include-data-dir` does not copy executables, so `smartctl.exe` has to be added with `--include-data-files`.
* **`No tool module 'ilink' found` (SCons)** - Nuitka found no C compiler. Install Visual Studio Build Tools or add `--mingw64`.
* **`^` is not recognized in PowerShell** - put the whole command on one line.
* **The exe starts and closes at once** - run `python main.py` in an administrator console to see the traceback.
* **Antivirus flags the exe** - unsigned Nuitka builds are often flagged by heuristics. Check on VirusTotal and report a false positive to the vendor.
* **A build is not reproducible on another PC** - use the same Python and Nuitka versions as the CI workflow.