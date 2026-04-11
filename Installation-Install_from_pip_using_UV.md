# Install from pip using UV

PyAEDT and PyEDB are available on PyPI. 

UV is an ultra-fast, lightweight Python package manager that promises to eliminate the headaches of managing dependencies in Python projects. This guide uses uv to manage Python environment and packages.

❗If your program will run Python from another environement other than the one created by uv, Python will fail. See https://github.com/astral-sh/python-build-standalone/issues/596 for more information. If this is the case, please use pip only.


## 1. Install UV

✅ Windows (PowerShell)

Open **PowerShell** and run:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```
Close and reopen PowerShell, then verify:
```
uv --version
```

✅ Linux

Open a **Terminal** and run:
```powershell
curl -Ls https://astral.sh/uv/install.sh | sh
```
Reload your shell configuration (or open a new terminal):

```powershell
source ~/.bashrc
# or, if using zsh:
source ~/.zshrc
```

Verify the installation
```powershell
uv --version
```

✅ Notes

If uv is not found on Linux, try
```powershell
~/.cargo/bin/uv --version
```

To permanently fix this, add to your shell config
```powershell
export PATH="$HOME/.cargo/bin:$PATH"
```

## 2. Install Python

```powershell
uv python install 3.12
```

See installed Python versions
```
uv python list
```

## 3. Create a virtual environment

Create a uv project
```powershell
uv init pyaedt-env
```

Create a virtual environment
```powershell
cd pyaedt-env
uv venv --python 3.12
```

Activate the environment

✅ Windows
```powershell
.venv\Scripts\activate
```

✅ Linux
```powershell
source .venv/bin/activate
```

## 4. Install PyAEDT/PyEDB

PyEDB will be installed together. When PyAEDT is installed, PyEDB is installed automatically.
```powershell
uv add pyaedt
```
Check PyAEDT and PyEDB versions
```powershell
uv pip show pyaedt pyedb
```

## 5. Update PyAEDT and PyEDB

```powershell
uv add pyaedt pyedb --upgrade
```

## 6. Usefull UV commands

Launch Python console
```powershell
uv run python
```
