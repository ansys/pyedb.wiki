# Table of Contents
1. [Option 1. Install from PyAEDT installer](#Option-1-Install-from-PyAEDT-installer)
2. [Option 2. Install through pip](#Option-2-Install-through-pip)
3. [Option 3. Install using uv](#Option-3-Install-using-uv)

---

## Option 1. Install from PyAEDT installer

This option is recommended if you only want to use extensions from extension mananger. Follow the guide from [here](https://aedt.docs.pyansys.com/version/stable/Getting_started/Installation.html#install-from-pyaedt-installer). PyAEDT installer installs both PyAEDT and PyEDB. The PyAEDT buttons will show up in AEDT-> Automation tab.

A Python virtual environment is created in `%AppData%\.pyaedt_env\3_10` using Python from AEDT standard installation folder. This venv can be activated by 

```
%AppData%\.pyaedt_env\3_10\Scripts\activate
```

## Option 2. Install through pip
This option is recommended if you want to write your own script. You have full control of the Python environment.

```
pip install pyaedt
```

PyEDB is a dependency to PyAEDT.

Check PyAEDT and PyEDB versions
```
pip show pyaedt pyedb
```

## Option 3. Install using uv
This option is recommended if you want to write your own script. You have full control of the Python environment.
1. Install uv.
Open PowerShell and run:
```
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```
Then reopen PowerShell and check:
```
uv --version
```

2. Install Python
```
uv python install 3.12
```
See installed Python versions
```
uv python list
```
Pin Python if there are multiple Python versions installed
```
uv python pin 3.12
```


3. Install PyEDB in a virtual environment

Create a uv project

```
uv init pyaedt-env
```
Create a virtual environment
```
cd pyaedt-env
uv venv --python 3.12
```
Activate the environment
```
.venv\Scripts\activate
```

Add PyAEDT library. PyEDB will be installed together.
```
uv add pyaedt
```
Check PyAEDT and PyEDB versions
```
uv pip show pyaedt pyedb
```

Launch Python console
```
uv run python
```