# 📦 Installation Guide

## System Requirements

* **Python**: 2.7+ or 3.6+
* **OS**: Windows, Linux, macOS
* **Memory**: Minimal (< 1MB)

## 🚀 Quick Installation

### From PyPI (Recommended)
```bash
pip install configset
```

### With Enhanced Features
```bash
# Install with optional dependencies for colors and formatting
pip install configset[full]
```

### From Source
```bash
git clone https://github.com/cumulus13/configset.git
cd configset
pip install -e .
```

### Latest Development Version
```bash
pip install git+https://github.com/cumulus13/configset.git
```

## 🎨 Optional Dependencies

| Package | Purpose | Command |
|---------|---------|---------|
| `rich` | Enhanced terminal output | `pip install rich` |
| `jsoncolor` | JSON syntax highlighting | `pip install jsoncolor` |
| `make-colors` | Cross-platform colors | `pip install make-colors` |

## ✅ Verify Installation

```python
import configset
print(f"ConfigSet version: {configset.__version__}")

# Quick test
config = configset.ConfigSet()
print("✅ ConfigSet installed successfully!")
```

## 🔧 Development Installation

For contributors:

```bash
# 1. Clone and setup
git clone https://github.com/cumulus13/configset.git
cd configset

# 2. Create virtual environment  
python -m venv venv
source venv/bin/activate  # Linux/macOS
# venv\Scripts\activate   # Windows

# 3. Install dev dependencies
pip install -e .[dev]
pip install pytest pytest-cov black isort mypy

# 4. Run tests
pytest tests/ --cov=configset
```

## 🐛 Troubleshooting Installation

### Permission Issues
```bash
# Use --user flag
pip install --user configset

# Or use virtual environment
python -m venv myenv
source myenv/bin/activate
pip install configset
```

### Python 2 Issues
```bash
# Use pip2 explicitly
pip2 install configset

# Or specify Python version
python2 -m pip install configset
```

### Import Errors
```python
# Check installation
import sys
print(sys.path)

# Verify module location
import configset
print(configset.__file__)
```
