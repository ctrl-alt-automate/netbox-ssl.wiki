# Installation

This guide covers installing the NetBox SSL Plugin.

## Requirements

- NetBox 4.4.x or 4.5.x
- Python 3.10 or higher
- PostgreSQL (included with NetBox)
- Redis (included with NetBox)

## Installation Methods

### Via pip (Recommended)

```bash
pip install netbox-ssl
```

### Via Source

```bash
cd /opt/netbox/netbox
git clone https://github.com/ctrl-alt-automate/netbox-ssl.git
pip install ./netbox-ssl
```

### Using Docker

If running NetBox in Docker, add the plugin to your Docker image or mount it as a volume.

```dockerfile
# Dockerfile
FROM netboxcommunity/netbox:v4.5

RUN pip install netbox-ssl
```

## Configuration

Add the plugin to your NetBox `configuration.py`:

```python
PLUGINS = [
    "netbox_ssl",
]

PLUGINS_CONFIG = {
    "netbox_ssl": {
        "expiry_warning_days": 30,  # Days before expiry to show warning
        "expiry_critical_days": 14,  # Days before expiry to show critical
    },
}
```

## Database Migration

After configuring the plugin, run migrations:

```bash
cd /opt/netbox/netbox
python manage.py migrate netbox_ssl
```

## Verify Installation

Restart NetBox services:

```bash
sudo systemctl restart netbox netbox-rq
```

Verify the plugin is loaded:

```bash
python manage.py check --tag netbox_ssl
```

Navigate to **Plugins > SSL Certificates** in the NetBox UI to confirm the plugin is working.

## Upgrading

To upgrade to a new version:

```bash
pip install --upgrade netbox-ssl
python manage.py migrate netbox_ssl
sudo systemctl restart netbox netbox-rq
```

## Uninstallation

1. Remove from `PLUGINS` in `configuration.py`
2. Run migrations to remove database tables:
   ```bash
   python manage.py migrate netbox_ssl zero
   ```
3. Uninstall the package:
   ```bash
   pip uninstall netbox-ssl
   ```
