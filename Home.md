# NetBox SSL Plugin

Welcome to the NetBox SSL Plugin documentation!

**Project Janus** is a NetBox plugin for TLS/SSL certificate management. It provides a "Single Source of Truth" for tracking certificates across your infrastructure.

## Quick Links

- [[Installation]] - Get started with the plugin
- [[Configuration]] - Configure plugin settings
- [[Usage]] - Learn how to use the plugin
- [[API]] - REST API and GraphQL reference
- [[Data Models]] - Certificate and Assignment models
- [[Development]] - Contributing and development guide

## Features

- **Smart Import**: Paste PEM certificates with automatic X.509 parsing
- **Janus Renewal Workflow**: Replace & Archive with automatic assignment transfer
- **Certificate Assignments**: Link certificates to Services, Devices, and VMs
- **Expiry Dashboard**: Widget showing expiring and expired certificates
- **Multi-Tenancy**: Full tenant isolation support
- **Full API**: REST API and GraphQL support

## Compatibility

| NetBox Version | Plugin Version | Status |
|----------------|----------------|--------|
| 4.5.x          | 0.1.x          | Primary |
| 4.4.x          | 0.1.x          | Supported |
| 4.3.x and older| -              | Unsupported |

## Security Philosophy

- **No private key storage** - Private keys are never stored in the database
- **Private key rejection** - PEM input containing private keys is rejected
- **Key location hints** - Optional field for documenting key storage location (e.g., Vault path)

## Getting Help

- [GitHub Issues](https://github.com/ctrl-alt-automate/netbox-ssl/issues) - Report bugs or request features
- [NetBox Slack](https://netdev.chat/) - Community chat
