# Plugins

> **Extend Namecheap DNS Manager with custom functionality**

Namecheap DNS Manager features a **plugin system** that allows you to extend functionality for specific use cases.

---

## 🔌 Built-in Plugins

### Migadu Email Hosting

The **Migadu** plugin helps you set up DNS records for Migadu email hosting.

#### Commands

| Command | Description | Example |
|---------|-------------|---------|
| `migadu setup <domain>` | Set up all required DNS records | `namecheap-dns migadu setup example.com` |
| `migadu verify <domain>` | Verify DNS records are correct | `namecheap-dns migadu verify example.com` |
| `migadu remove <domain>` | Remove Migadu DNS records | `namecheap-dns migadu remove example.com` |

#### Example Workflow

<details>
<summary><strong>Complete Migadu setup example</strong></summary>

```bash
# 1. Preview changes (dry-run)
namecheap-dns migadu setup example.com --dry-run

# Output:
# 🔍 Dry-run mode: Previewing changes...
# Would add: MX record @ -> mx.migadu.com (priority: 10)
# Would add: TXT record @ -> "v=spf1 include:spf.migadu.com ~all"
# Would add: CNAME record autoconfig -> autoconfig.migadu.com
# ...

# 2. Apply changes
namecheap-dns migadu setup example.com

# Output:
# ✅ Successfully set up Migadu DNS records for example.com
# ✅ Added MX record
# ✅ Added SPF record
# ✅ Added DKIM records
# ✅ Added DMARC record
# ✅ Added autoconfig records

# 3. Verify setup
namecheap-dns migadu verify example.com

# Output:
# ✅ All Migadu DNS records are correctly configured
```

</details>

---

## 📋 Plugin Management

### List All Plugins

```bash
namecheap-dns plugin list
```

**Example Output:**
```
Available Plugins:
📦 migadu (v1.0.0)
   Migadu email hosting setup and management
```

### Get Plugin Information

```bash
namecheap-dns plugin info migadu
```

**Output includes:**
- ✅ Plugin name and version
- ✅ Description
- ✅ Available commands with details

## Creating Custom Plugins

Plugins are Go packages that implement the `plugin.Plugin` interface.

### Plugin Interface

```go
type Plugin interface {
    Name() string
    Description() string
    Version() string
    Commands() []Command
}
```

### Quick Start

1. **Create plugin package**: `pkg/plugin/myplugin/`
2. **Implement interface**: Implement all required methods
3. **Register plugin**: Add to `cmd/root.go`
4. **Test**: Use `namecheap-dns plugin list` to verify

### Key Components

1. **Plugin Registration**: Plugins must be registered in `cmd/root.go`
2. **Command Execution**: Commands receive a `Context` with DNS service access
3. **Output Handling**: Use `ctx.Output` for user-facing messages

### Best Practices

- Validate all inputs
- Support `--dry-run` flag
- Check for existing records before modifying
- Provide clear error messages
- Use DNS constants from `pkg/dns` package

## Plugin Development

For detailed plugin development guide, see:
- [Plugin README](https://github.com/SamyRai/namecheap/blob/master/pkg/plugin/README.md)
- [Plugin Example](https://github.com/SamyRai/namecheap/blob/master/pkg/plugin/EXAMPLE.md)

## Contributing Plugins

If you create a useful plugin, consider contributing it back to the project:

1. Fork the repository
2. Create your plugin in `pkg/plugin/<plugin-name>/`
3. Register it in `cmd/root.go`
4. Add tests
5. Submit a pull request

