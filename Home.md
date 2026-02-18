# Windows Event Automation Engine

Welcome to the WinEventEngine documentation! This wiki contains everything you need to understand, configure, and extend the engine.

## What is WinEventEngine?

A universal event automation system for Windows that monitors system events (file changes, window activity, process creation, registry modifications) and executes automated actions based on configurable rules.

## Key Features

- **Event Monitoring**: File system, windows, processes, and registry
- **Rule Engine**: Pattern-based matching with Lua scripting
- **Web Dashboard**: Real-time monitoring at `http://localhost:9090`
- **Windows Service**: Run as background service
- **Plugin System**: Write custom actions in Lua

## Quick Start

```bash
# Run with a config file
engine.exe -c config.toml

# Access the dashboard
open http://127.0.0.1:9090
```

## Documentation

### Getting Started
- **[Configuration Reference](Configuration-Reference)** - Complete configuration options
- **[Event Types](Event-Types)** - All available events and their data

### Custom Actions
- **[Lua Scripting API](Lua-Scripting-API)** - Write custom actions in Lua

### Monitoring & Debugging
- **[Web Dashboard](Web-Dashboard)** - Real-time monitoring and metrics
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

### Development
- **[Architecture](Architecture)** - Technical deep-dive into the system
- **[Contributing](../CONTRIBUTING.md)** - How to contribute to the project

## Quick Links

- [GitHub Repository](https://github.com/stylebending/win_event_engine)
- [Releases](https://github.com/stylebending/win_event_engine/releases)
- [Issues](https://github.com/stylebending/win_event_engine/issues)
- [License: MIT](../LICENSE)

## Version

Current version: **v0.2.0**

---

*Built with ❤️ in Rust for Windows automation*
