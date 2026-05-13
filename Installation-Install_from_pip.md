# Install from pip

PyAEDT and PyEDB are available on PyPI. 

## 1. Install Python

Install Python 3.10 or a supported newer version from the official Python downloads page:

https://www.python.org/downloads/

Verify the installation:

```powershell
python --version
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

UV is an ultra-fast, lightweight Python package manager. We are going to use uv to install Python libraries.

```
python -m pip install --upgrade pip
pip install uv
```

## 4. Install PyAEDT/PyEDB

When PyAEDT is installed, PyEDB is installed automatically.
```powershell
uv pip install pyaedt[all]
```
Check PyAEDT and PyEDB versions
```powershell
uv pip show pyaedt pyedb
```

## 5. Update PyAEDT and PyEDB

```powershell
uv pip install -U pyaedt
uv pip install -U pyedb
```

## 6. Update PyAEDT and PyEDB to the Dev version

Get Dev version
```
pip install git+https://github.com/ansys/pyedb.git@main
```

Get a specific branch
```
pip install git+https://github.com/ansys/pyedb.git@[branch_name]
```

To switch to another branch. It has to first revert back to the released version.

Revert to released version 
```
pip install -U pyedb
```

See git installtion guide [here](Installation-Git)