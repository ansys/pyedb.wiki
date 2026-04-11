# Install from pip

PyAEDT and PyEDB are available on PyPI.

This guide uses standard Python virtual environments and `pip` only.

## 1. Install Python

Install Python 3.12 or a supported newer version from the official Python downloads page:

https://www.python.org/downloads/

Verify the installation:

```powershell
python --version
```

If `python` is not available on your system, try:

```powershell
py --version
```

## 2. Create a virtual environment

Create a project folder and move into it:

```powershell
mkdir pyaedt-env
cd pyaedt-env
```

Create a virtual environment:

```powershell
python -m venv .venv
```

If needed on Windows, use:

```powershell
py -m venv .venv
```

## 3. Activate the environment

✅ Windows

```powershell
.venv\Scripts\Activate.ps1
```

✅ Linux

```bash
source .venv/bin/activate
```

After activation, upgrade `pip`:

```bash
python -m pip install --upgrade pip
```

## 4. Install PyAEDT and PyEDB

When `pyaedt` is installed, `pyedb` is installed automatically.

```powershell
python -m pip install pyaedt
```

Check the installed versions:

```powershell
python -m pip show pyaedt pyedb
```

## 5. Update PyAEDT and PyEDB

```powershell
python -m pip install --upgrade pyaedt pyedb
```

## 6. Useful pip commands

List installed packages:

```powershell
python -m pip list
```
