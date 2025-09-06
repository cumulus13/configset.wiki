# Welcome to ConfigSet Wiki

ConfigSet is a powerful and flexible configuration management library for Python that supports both INI and JSON formats with automatic type conversion, list/dictionary parsing, and class-based interfaces.

## 📚 Quick Navigation

* [📦 Installation](Installation) - Get started with ConfigSet
* [🚀 Quick Start](Quick-Start) - Basic usage examples  
* [📚 API Reference](API-Reference) - Complete API documentation
* [🎯 Examples](Examples) - Real-world usage examples
* [🖥️ CLI Usage](CLI-Usage) - Command line interface
* [🗃️ Advanced Usage](Advanced-Usage) - Advanced features
* [🔧 Configuration Files](Configuration-Files) - File formats
* [🏛️ Class-Based Config](Class-Based-Config) - OOP approach
* [📈 Migration Guide](Migration-Guide) - Upgrade instructions
* [🐛 Troubleshooting](Troubleshooting) - Common issues
* [❓ FAQ](FAQ) - Frequently asked questions

## ✨ Key Features

* ✅ **INI & JSON Support** - Handle both configuration formats
* ✅ **Auto Type Conversion** - Strings automatically convert to proper types  
* ✅ **List & Dict Parsing** - Parse complex data structures
* ✅ **Class-Based Interface** - OOP configuration management
* ✅ **CLI Tools** - Command line configuration management
* ✅ **Python 2/3 Compatible** - Works across Python versions

## 🎯 Getting Started

```python
from configset import ConfigSet

# Basic usage
config = ConfigSet('myapp.ini')
config.write_config('database', 'host', 'localhost')
host = config.get_config('database', 'host')
```

## 📞 Getting Help

* [🐛 Report Issues](https://github.com/cumulus13/configset/issues)
* [💬 Discussions](https://github.com/cumulus13/configset/discussions)  
* [📧 Email Support](mailto:licface@yahoo.com)

---
**Made with ❤️ by [Hadi Cahyadi](mailto:cumulus13@gmail.com)**
