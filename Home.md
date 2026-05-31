# ZoneKit

**A unified command-line interface for managing DNS zones and records across multiple providers.**

![Version](https://img.shields.io/badge/version-0.1.0-blue?style=flat-square)
![Status](https://img.shields.io/badge/status-pre--1.0.0-orange?style=flat-square)
![Go](https://img.shields.io/badge/Go-1.22+-00ADD8?style=flat-square&logo=go)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

> **Note:** This is a community-maintained project currently in active development (pre-1.0.0). Use in production at your own discretion.

## Key Features

- **Multi-Provider Support** - Work with Namecheap, Cloudflare, and other DNS providers
- **Multi-Account Management** - Configure and switch between multiple accounts seamlessly
- **Domain Operations** - List, check availability, and manage domain settings
- **DNS Management** - Full CRUD operations for DNS records with validation
- **Bulk Operations** - Execute multiple DNS changes efficiently
- **Plugin System** - Extensible architecture for custom functionality
- **Secure by Default** - Encrypted storage with file permission controls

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

| Resource       | Link                                                                          |
| -------------- | ----------------------------------------------------------------------------- |
| **Repository** | [github.com/SamyRai/zonekit](https://github.com/SamyRai/zonekit)              |
| **Issues**     | [Report Issues](https://github.com/SamyRai/zonekit/issues)                    |
| **Releases**   | [View Releases](https://github.com/SamyRai/zonekit/releases)                  |
| **License**    | [MIT License](https://github.com/SamyRai/zonekit/blob/master/LICENSE)         |
| **Versioning** | [VERSIONING.md](https://github.com/SamyRai/zonekit/blob/master/VERSIONING.md) |

---

## Version Information

| Version   | Status      | Release Date |
| --------- | ----------- | ------------ |
| **0.1.0** | Pre-release | 2025-11-22   |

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
