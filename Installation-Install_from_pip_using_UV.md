# Install from pip using UV

PyAEDT and PyEDB are available on PyPI. 

UV is an ultra-fast, lightweight Python package manager that promises to eliminate the headaches of managing dependencies in Python projects. This guide uses uv to manage Python environment and packages.

## 1. Install Python

Install Python 3.10 or a supported newer version from the official Python downloads page:

https://www.python.org/downloads/

Verify the installation:

```powershell
py --version
```

## 2. Create a virtual environment

✅ Windows (PowerShell)

```powershell
python -m venv pyaedt_venv
# Activate this env
pyaedt_venv\Scripts\activate
```

✅ Linux

```
python3 -m venv ~/pyaedt_venv
# Activate this env
source ~/pyaedt_venv/bin/activate
```


## 3. Upgrade pip and install uv
We are going to install uv in this environment for compatibility reason.
```
python -m pip install --upgrade pip
pip install uv
uv pip install pyaedt[all]
```

## 4. Install PyAEDT/PyEDB

When PyAEDT is installed, PyEDB is installed automatically.
```powershell
uv add pyaedt[all]
```
Check PyAEDT and PyEDB versions
```powershell
uv pip show pyaedt pyedb
```

## 5. Update PyAEDT and PyEDB

```powershell
uv add pyaedt pyedb --upgrade
```
