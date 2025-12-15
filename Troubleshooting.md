# Troubleshooting

> **Solve common issues and get help**

---

## Common Issues and Solutions

### Configuration Issues

<details>
<summary><strong>"No config file found"</strong></summary>

**Problem:** The tool cannot find your configuration file.

**Solution:**

```bash
# Create a new config file
zonekit config init

# Or manually create it
mkdir -p ~/.zonekit.yaml
# Edit the file with your credentials
```

**Check:**
- File exists at `~/.zonekit.yaml` or `./configs/.zonekit.yaml`
- File has correct permissions (`chmod 600`)
- File is readable

</details>

<details>
<summary><strong>"Account not found"</strong></summary>

**Problem:** The specified account doesn't exist.

**Solution:**

```bash
# List all available accounts
zonekit account list

# Verify account name spelling
# Create the account if it doesn't exist
zonekit account add <account-name>
```

**Check:**
- Account name is spelled correctly
- Account exists in config file
- Use `account list` to see all accounts

</details>

### API Connection Issues

<details>
<summary><strong>"API connection failed"</strong></summary>

**Possible causes:**

| Cause | How to Check | Solution |
|-------|--------------|----------|
| Incorrect API credentials | `zonekit account show` | Update credentials in provider settings |
| IP not whitelisted | `curl ifconfig.me` | Add IP to provider whitelist (Namecheap) |
| Sandbox in production | `zonekit account show \| grep sandbox` | Set `use_sandbox: false` |
| Wrong provider | `zonekit account show` | Verify `provider` field matches intended provider |
| Network issues | `ping api.namecheap.com` | Check internet connection |

**Solutions:**

```bash
# 1. Verify your account configuration
zonekit account show

# 2. Check if using sandbox mode
zonekit account show | grep sandbox

# 3. Verify your IP address
curl ifconfig.me

# 4. Update IP in provider API settings if changed
# For Namecheap: Profile → Tools → API Access → Whitelist IP
```

</details>

#### "Invalid API key"

**Problem:** The API key is incorrect or expired.

**Solution:**
1. Log in to your DNS provider account (e.g., Namecheap)
2. Go to API settings (for Namecheap: **Profile** → **Tools** → **API Access**)
3. Verify your API key
4. Update it in your config:
   ```bash
   zonekit account edit <account-name>
   ```

#### "IP address not whitelisted"

**Problem:** Your current IP address is not in the whitelist (applies to Namecheap provider).

**Solution:**
1. Get your current IP:
   ```bash
   curl ifconfig.me
   ```
2. Add it to provider API whitelist:
   - For Namecheap: Go to **Profile** → **Tools** → **API Access**
   - Add your IP address
3. Update config if IP changed:
   ```bash
   zonekit account edit <account-name>
   ```

### DNS Record Issues

#### "Record already exists"

**Problem:** Trying to add a record that already exists.

**Solution:**
```bash
# List existing records
zonekit dns list <domain>

# Update instead of add
zonekit dns update <domain> <host> <type> <value>

# Or delete first, then add
zonekit dns delete <domain> <host> <type>
zonekit dns add <domain> <host> <type> <value>
```

#### "Record not found"

**Problem:** Trying to update/delete a record that doesn't exist.

**Solution:**
```bash
# Verify the record exists
zonekit dns list <domain> | grep <host>

# Check exact hostname and type
# Use '@' for root domain, not empty string
```

#### "Invalid record type"

**Problem:** Using an unsupported record type.

**Solution:**
Supported types: `A`, `AAAA`, `CNAME`, `MX`, `TXT`, `NS`, `SRV`

```bash
# Use correct type
zonekit dns add example.com www A 192.0.2.1
```

### Domain Issues

#### "Domain not found"

**Problem:** The domain doesn't exist in your account.

**Solution:**
```bash
# List all your domains
zonekit domain list

# Verify domain name spelling
# Check if using correct account
zonekit --account <account-name> domain list
```

#### "Domain not available"

**Problem:** Domain is not available for registration.

**Solution:**
- Domain may already be registered
- Domain may be in redemption period
- Check domain status:
  ```bash
  zonekit domain check <domain>
  ```

### Permission Issues

#### "Permission denied" on config file

**Problem:** Config file has wrong permissions.

**Solution:**
```bash
# Fix permissions
chmod 600 ~/.zonekit.yaml
chmod 600 ./configs/.zonekit.yaml
```

### Build/Installation Issues

#### "Command not found"

**Problem:** Binary not in PATH.

**Solution:**
```bash
# Add to PATH
export PATH=$PATH:/path/to/zonekit

# Or install to system
make install

# Or use full path
/path/to/zonekit --version
```

#### Build errors

**Problem:** Errors when building from source.

**Solution:**
```bash
# Ensure Go 1.22+ is installed
go version

# Update dependencies
go mod download
go mod tidy

# Clean and rebuild
make clean
make build
```

## Getting More Help

### Check Logs

The tool may output error messages to stderr. Check the output for detailed error information.

### Enable Verbose Mode

Some commands support verbose output:
```bash
zonekit domain list -v
```

### Report Issues

If you encounter a bug or need help:
1. Check existing issues: https://github.com/SamyRai/zonekit/issues
2. Create a new issue with:
   - Error message
   - Steps to reproduce
   - Your configuration (mask API keys)
   - Version: `zonekit --version`

### Community Support

- GitHub Issues: https://github.com/SamyRai/zonekit/issues
- GitHub Discussions: (if enabled)

## Debug Mode

For advanced debugging, you can:

1. Check configuration:
   ```bash
   zonekit config show
   ```

2. Validate configuration:
   ```bash
   zonekit config validate
   ```

3. Test API connection:
   ```bash
   zonekit account show
   zonekit domain list
   ```

