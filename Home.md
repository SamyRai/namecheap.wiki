# ZoneKit Wiki

> **Welcome to the ZoneKit documentation wiki!**

<div align="center">

![Version](https://img.shields.io/badge/version-0.1.0-blue?style=flat-square)
![Status](https://img.shields.io/badge/status-pre--1.0.0-orange?style=flat-square)
![Go](https://img.shields.io/badge/Go-1.22+-00ADD8?style=flat-square&logo=go)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

</div>

---

## ⚠️ Important Notice

> **Warning**
>
> **This is an independent, community-maintained project.**
>
> **Current Status: Pre-1.0.0 Release (v0.1.0)**
>
> This tool is currently in active development and has **not reached version 1.0.0**. Use at your own risk and responsibility.

---

## Documentation Index

| Section | Description | Link |
|---------|-------------|------|
| **Installation** | Get started with installation | [Installation Guide →](Installation) |
| **Configuration** | Set up accounts and credentials | [Configuration Guide →](Configuration) |
| **Usage** | Learn how to use the tool | [Usage Guide →](Usage) |
| **Plugins** | Extend functionality with plugins | [Plugins Documentation →](Plugins) |
| **Troubleshooting** | Solve common issues | [Troubleshooting Guide →](Troubleshooting) |
| **Contributing** | Contribute to the project | [Contributing Guide →](Contributing) |

## What is ZoneKit?

A command-line interface for managing DNS zones and records across multiple providers with **multi-account support**.

### Key Features

- **Multi-Provider Support**: Support for multiple DNS providers (Namecheap, Cloudflare, and more)
- **Multi-Account Management**: Configure and switch between multiple provider accounts
- **Domain Management**: List, check, and manage your domains
- **DNS Management**: Create, update, and delete DNS records
- **Bulk Operations**: Perform multiple DNS operations at once
- **Account Switching**: Easy switching between different accounts
- **Plugin System**: Extensible plugin architecture for custom functionality
- **Secure Configuration**: API keys and credentials stored securely

## Quick Start

> **Get up and running in 3 steps:**

1. **[Install the tool](Installation)** - Build from source or download binaries
2. **[Configure your accounts](Configuration)** - Set up your DNS provider API credentials
3. **[Start using it](Usage)** - Manage your domains and DNS records

```bash
# Quick install and setup
git clone https://github.com/SamyRai/zonekit.git
cd zonekit
make build
./build/zonekit account add
```

---

## Repository Links

| Resource | Link |
|----------|------|
| **Repository** | [github.com/SamyRai/zonekit](https://github.com/SamyRai/zonekit) |
| **Issues** | [Report Issues](https://github.com/SamyRai/zonekit/issues) |
| **Releases** | [View Releases](https://github.com/SamyRai/zonekit/releases) |
| **License** | [MIT License](https://github.com/SamyRai/zonekit/blob/master/LICENSE) |
| **Versioning** | [VERSIONING.md](https://github.com/SamyRai/zonekit/blob/master/VERSIONING.md) |

---

## Version Information

| Version | Status | Release Date |
|---------|--------|--------------|
| **0.1.0** | Pre-release | 2025-11-22 |

> **Note:** For detailed version management, see [VERSIONING.md](https://github.com/SamyRai/zonekit/blob/master/VERSIONING.md) in the main repository.

---

## Example Usage

```bash
# List all domains
zonekit domain list

# Add a DNS record
zonekit dns add example.com www A 192.0.2.1

# Switch between accounts
zonekit account switch work
zonekit domain list
```

For more examples, see the [Usage Guide](Usage).

