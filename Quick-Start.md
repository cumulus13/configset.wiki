# 🚀 Quick Start Guide

Get up and running with ConfigSet in minutes!

## 📋 Basic INI Configuration

```python
from configset import ConfigSet

# Create config instance
config = ConfigSet('myapp.ini')

# Write configuration
config.write_config('database', 'host', 'localhost')
config.write_config('database', 'port', 5432)
config.write_config('database', 'ssl', True)

# Read configuration (automatic type conversion!)
host = config.get_config('database', 'host')    # 'localhost' (str)
port = config.get_config('database', 'port')    # 5432 (int)
ssl = config.get_config('database', 'ssl')      # True (bool)
```

## 🏛️ Class-Based Configuration

```python
from configset import CONFIG

class AppConfig(CONFIG):
    CONFIGFILE = 'app.ini'

# Use as class methods
AppConfig.write_config('api', 'endpoint', 'https://api.example.com')
endpoint = AppConfig.get_config('api', 'endpoint')

# Or use instances with attribute access
config = AppConfig()
config.api_key = 'secret123'
config.debug_mode = True

print(f"API Key: {config.api_key}")  # API Key: secret123
```

## 📝 Working with Lists

```python
config = ConfigSet('servers.ini')

# Write lists (multiple formats supported)
config.write_config('cluster', 'servers', 'web1.com, web2.com, web3.com')
config.write_config('cluster', 'ports', '[8080, 8081, 8082]')
config.write_config('cluster', 'features', '''
    load_balancer
    ssl_support  
    monitoring
''')

# Read as lists (automatic parsing)
servers = config.get_config_as_list('cluster', 'servers')
# Returns: ['web1.com', 'web2.com', 'web3.com']

ports = config.get_config_as_list('cluster', 'ports') 
# Returns: [8080, 8081, 8082]
```

## 🗃️ Working with Dictionaries

```python
config = ConfigSet('settings.ini')

# Write dictionaries
config.write_config('limits', 'quotas', 'users:1000, files:5000, bandwidth:100')
config.write_config('api', 'headers', '{"Content-Type": "application/json", "Accept": "application/json"}')

# Read as dictionaries
quotas = config.get_config_as_dict('limits', 'quotas')
# Returns: {'users': 1000, 'files': 5000, 'bandwidth': 100}

headers = config.get_config_as_dict('api', 'headers')
# Returns: {'Content-Type': 'application/json', 'Accept': 'application/json'}
```

## 🖥️ Command Line Usage

```bash
# Read all configuration
python -m configset myapp.ini --all

# Read specific value  
python -m configset myapp.ini --read --section database --option host

# Write configuration
python -m configset myapp.ini --write --section database --option host --value localhost

# Parse as list
python -m configset myapp.ini --read --section cluster --option servers --list
```

## 🔍 Search and Remove

```python
config = ConfigSet('myapp.ini')

# Search for sections/options
found = config.find('database')  # True if found
config.find('host', verbose=True)  # Print all matches

# Remove operations
config.remove_config('old_section')              # Remove entire section
config.remove_config('database', 'old_option')   # Remove specific option
```

## 🎯 Real-World Example

```python
from configset import CONFIG

class DatabaseConfig(CONFIG):
    CONFIGFILE = 'database.ini'
    
    @classmethod
    def get_connection_string(cls):
        host = cls.get_config('database', 'host', 'localhost')
        port = cls.get_config('database', 'port', 5432)
        db = cls.get_config('database', 'name', 'myapp')
        user = cls.get_config('database', 'user', 'admin')
        return f"postgresql://{user}@{host}:{port}/{db}"

# Usage
db_config = DatabaseConfig()
db_config.database_host = 'prod-server.com'
db_config.database_port = 5432
db_config.database_name = 'production'

connection_string = db_config.get_connection_string()
print(connection_string)  # postgresql://admin@prod-server.com:5432/production
```

## ✨ Type Conversion Magic

ConfigSet automatically converts strings to appropriate types:

```python
config.write_config('app', 'debug', 'true')      # String input
debug = config.get_config('app', 'debug')        # Returns: True (boolean)

config.write_config('app', 'timeout', '30')      # String input  
timeout = config.get_config('app', 'timeout')    # Returns: 30 (integer)

config.write_config('app', 'rate', '1.5')        # String input
rate = config.get_config('app', 'rate')          # Returns: 1.5 (float)
```

## 🎉 What's Next?

Now that you've got the basics, explore:

* [📚 API Reference](API-Reference) - Complete method documentation
* [🎯 Examples](Examples) - More real-world examples  
* [🗃️ Advanced Usage](Advanced-Usage) - Power user features
* [🖥️ CLI Usage](CLI-Usage) - Full command line reference
