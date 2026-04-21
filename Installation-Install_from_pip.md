# Install from pip using UV

PyAEDT and PyEDB are available on PyPI. 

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
```'
## 3. Upgrade pip and install uv

UV is an ultra-fast, lightweight Python package manager. We are going to use uv to install Python libraries.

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
