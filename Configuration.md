# Configuration

This page covers the configuration options for the NetBox SSL Plugin.

## Plugin Configuration

Add the following to your `configuration.py`:

```python
PLUGINS = [
    "netbox_ssl",
]

PLUGINS_CONFIG = {
    "netbox_ssl": {
        # Configuration options go here
    },
}
```

## Available Options

### Expiry Thresholds

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `expiry_warning_days` | Integer | 30 | Days before expiry to show warning status |
| `expiry_critical_days` | Integer | 14 | Days before expiry to show critical status |

### Example Configuration

```python
PLUGINS_CONFIG = {
    "netbox_ssl": {
        "expiry_warning_days": 30,
        "expiry_critical_days": 14,
    },
}
```

## Custom Fields

You can add custom fields to certificates and assignments via the NetBox admin interface:

1. Navigate to **Admin > Customization > Custom Fields**
2. Create a new custom field
3. Set **Content Types** to include `netbox_ssl | certificate` or `netbox_ssl | certificateassignment`

## Permissions

The plugin uses NetBox's built-in permission system. Available permissions:

### Certificate Permissions
- `netbox_ssl.view_certificate` - View certificates
- `netbox_ssl.add_certificate` - Create certificates
- `netbox_ssl.change_certificate` - Modify certificates
- `netbox_ssl.delete_certificate` - Delete certificates

### Assignment Permissions
- `netbox_ssl.view_certificateassignment` - View assignments
- `netbox_ssl.add_certificateassignment` - Create assignments
- `netbox_ssl.change_certificateassignment` - Modify assignments
- `netbox_ssl.delete_certificateassignment` - Delete assignments

## Dashboard Widget

The expiry dashboard widget is automatically available. To add it to your dashboard:

1. Navigate to the NetBox dashboard
2. Click **Add Widget**
3. Select **Certificate Expiry**
4. Configure display options as desired

## Tags

Certificates and assignments support NetBox tags for organization and filtering:

1. Create tags via **Organization > Tags**
2. Apply tags when creating or editing certificates
3. Filter by tags in list views
