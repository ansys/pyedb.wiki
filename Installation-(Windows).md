# Table of Contents
1. Installation
    1. [Option 1. Install from PyAEDT installer](#Option-1-Install-from-PyAEDT-installer)
    2. [Option 2. Install through uv](#Option-2-Install-through-uv)
    3. [Option 3. Install reusing Python from AEDT installation](#Option-3-Install-reusing-Python-from-AEDT-installation)

---

## Option 1. Install from PyAEDT installer

This option is recommended if you only want to use extensions from extension mananger. PyAEDT installer installs both PyAEDT and PyEDB. It creates a Python virtual environment in %AppData%\.pyaedt_env\ using Python from AEDT standard installation folder. The PyAEDT buttons will show up in AEDT-> Automation tab.

Follow the guide from [here](https://aedt.docs.pyansys.com/version/stable/Getting_started/Installation.html#install-from-pyaedt-installer)

## Option 2. Install through uv
This option is recommended if you want to write your own sccript. You have full control of the Python environment.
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
Create a virtual environement in a uv project
```
uv init pyaedt-env
cd pyaedt-env
uv venv
uv .venv\Scripts\activate
```

Add PyAEDT library. PyEDB will be installed together.
```
uv add pyaedt
```
Check PyAEDT and PyEDB versions
```
uv pip show pyaedt pyedb
```

## Option 3. Install reusing Python from AEDT installation
This option is recommended if you don't have write access to C drive. Python comes with AEDT installation. It can be used to create virtual environment
```
"C:\Program Files\ANSYS Inc\v252\AnsysEM\common\commonfiles\CPython\3_10\winx64\python\python.exe" -m venv .venv
.venv\Scripts\activate
```

Install PyAEDT and PyEDB
```
pip install pyaedt
```

Check PyAEDT and PyEDB versions
```
pip show pyaedt pyedb
```
