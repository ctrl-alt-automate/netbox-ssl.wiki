# Usage

This guide covers the main workflows for using the NetBox SSL Plugin.

## Certificate Management

### Importing Certificates

1. Navigate to **Plugins > SSL Certificates > Certificates**
2. Click **Import** (or **Add** for manual entry)
3. Paste your certificate in PEM format:

```
-----BEGIN CERTIFICATE-----
MIIDXTCCAkWgAwIBAgIJAJC1H...
-----END CERTIFICATE-----
```

4. Optionally paste the certificate chain (intermediates + root)
5. Optionally specify a private key location hint
6. Click **Import Certificate**

The plugin automatically extracts:
- Common Name (CN)
- Subject Alternative Names (SANs)
- Validity period (valid_from, valid_to)
- Issuer information
- Serial number
- Key algorithm and size
- SHA256 fingerprint

> **Security Note**: Private keys are rejected. If your PEM contains `-----BEGIN PRIVATE KEY-----`, the import will fail.

### Duplicate Detection

The plugin checks for existing certificates with the same:
- Serial number AND issuer combination

If a duplicate is found, the import will be rejected with an error message.

### Renewal Detection (Janus Workflow)

When importing a certificate with a Common Name matching an existing certificate:

1. The plugin detects the potential renewal
2. Shows a comparison dialog:
   - Old certificate details
   - New certificate details
   - List of existing assignments
3. Choose one of:
   - **Renew & Transfer**: Creates new cert, copies all assignments, sets old cert status to "Replaced"
   - **Create as New**: Creates a separate certificate entry

## Certificate Assignments

### Assigning to Services (Recommended)

Service-level assignment provides port-level granularity:

1. Navigate to a certificate's detail page
2. Click **Assign** in the Assignments panel
3. Select a Service from the dropdown
4. Check **Primary** if this is the primary certificate
5. Add optional notes
6. Click **Save**

### Assigning to Devices or VMs

For device/VM-level assignments:

1. Navigate to a certificate's detail page
2. Click **Assign**
3. Select either a **Device** or **Virtual Machine**
4. Click **Save**

### Viewing Assignments

Assignments are visible in multiple places:
- **Certificate detail page**: Shows all objects the certificate is assigned to
- **Device/VM/Service detail pages**: Shows assigned certificates in a panel
- **Assignments list**: Global view of all assignments

## Certificate Status

Certificates have the following statuses:

| Status | Description |
|--------|-------------|
| **Active** | Certificate is valid and in use |
| **Expired** | Certificate validity period has ended |
| **Replaced** | Certificate was renewed (Janus workflow) |
| **Revoked** | Certificate was manually revoked |
| **Pending** | Certificate is awaiting deployment |

## Expiry Monitoring

### Dashboard Widget

The expiry widget shows:
- **Critical** (red): Expiring within 14 days
- **Warning** (orange): Expiring within 30 days
- **Expired** (dark red): Already expired
- **Orphan** (gray): No assignments

### Filtering by Expiry

In the certificate list view:
- Filter by `status` to find expired certificates
- Use `valid_to__lt` filter for custom date queries
- Sort by `valid_to` to see upcoming expirations

## Multi-Tenancy

### Tenant Assignment

Certificates can be assigned to tenants:

1. When creating/editing a certificate, select a **Tenant**
2. Assignments will validate tenant boundaries

### Tenant Validation

When assigning a certificate to a Device/VM/Service:
- If the certificate has a tenant, the target must have the same tenant (or no tenant)
- Cross-tenant assignments are rejected with a validation error

## Bulk Operations

### Bulk Import

For importing multiple certificates:
1. Navigate to **Certificates > Import**
2. Paste multiple PEM certificates (concatenated)
3. Each certificate will be imported separately

### Bulk Assignment

1. Select multiple certificates in the list view
2. Use the **Bulk Edit** action
3. Apply common settings (tenant, tags, etc.)
