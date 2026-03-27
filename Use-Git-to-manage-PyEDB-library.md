# Install Git 
## Linux

1. Compile Git locally
```
mkdir -p ~/.local/src ~/.local/bin
cd ~/.local/src
curl -LO https://mirrors.edge.kernel.org/pub/software/scm/git/git-2.44.0.tar.gz
tar xzf git-2.44.0.tar.gz
cd git-2.44.0
make configure
./configure --prefix=$HOME/.local
make && make install
```
2. Add to PATH
```
export PATH="$HOME/.local/bin:$PATH"
```

# Manage PyEDB Library
Upgrade PyEDB

```
pip install -U pyedb
```

Get Dev version
```
pip install git+https://github.com/ansys/pyedb.git@main"
```

Get a specific branch
```
pip install git+https://github.com/ansys/pyedb.git@[branch_name]"
```

To switch to another branch. It has to first revert back to the released version.

Revert to released version 
```
pip install -U pyedb
```
