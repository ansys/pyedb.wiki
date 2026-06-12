# Install Required Dependencies on Linux

For ansys electronics version below 2026 R1, PyEDB requires .NET 6.0 or above. Most Linux distributions **do not include .NET (.NET SDK or runtime) by default**. You must install it explicitly using one of these methods:

✅ Package manager (require root)

```bash
sudo dnf install dotnet-sdk-8.0    # Rocky / RHEL
sudo apt install dotnet-sdk-8.0    # Ubuntu / Debian
```

✅ User-local install (no root)
```bash
tar -xzf dotnet-sdk-8.0.401-linux-x64.tar.gz -C $HOME/dotnet
export PATH=$HOME/dotnet:$PATH
```

✅ Container

```bash
FROM mcr.microsoft.com/dotnet/sdk:8.0
```

### How to Check if .NET is Installed
```bash
dotnet --version
```
if you see:
```bash
command not found
```

.NET is **not installed**

## Install ICU

**ICU** is a core library that provides:
- Unicode text handling
- Locale-aware formatting (dates, numbers, currencies)
- Collation (string sorting)
- Internationalization support

Linux usually has ICU by default, but not always guaranteed. If ICU is missing, you must install it explicitly.

✅ On RPM-based systems (Rocky / RHEL)
```bash
rpm -qa | grep icu
```
✅ On Debian-based systems (Ubuntu)
```bash
dpkg -l | grep icu
```

