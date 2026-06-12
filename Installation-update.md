# 1. Update PyAEDT and PyEDB

```powershell
uv pip install -U pyaedt
uv pip install -U pyedb
```

# 2. Update PyAEDT and PyEDB to the Dev version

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