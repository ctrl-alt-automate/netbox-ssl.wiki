# Data Models

This page documents the database models used by the NetBox SSL Plugin.

## Certificate

The main model for storing certificate metadata.

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `common_name` | CharField(255) | Yes | Primary Common Name from subject |
| `serial_number` | CharField(255) | Yes | Certificate serial number (hex format) |
| `fingerprint_sha256` | CharField(95) | Yes | SHA256 fingerprint with colons |
| `issuer` | CharField(500) | Yes | Issuer Distinguished Name |
| `issuer_chain` | TextField | No | Intermediate and root certificates (PEM) |
| `valid_from` | DateTimeField | Yes | Certificate validity start |
| `valid_to` | DateTimeField | Yes | Certificate validity end |
| `sans` | JSONField | No | Subject Alternative Names (array) |
| `algorithm` | CharField(20) | Yes | Key algorithm (rsa, ecdsa, ed25519) |
| `key_size` | IntegerField | No | Key size in bits (null for Ed25519) |
| `status` | CharField(20) | Yes | Certificate status |
| `private_key_location` | CharField(500) | No | Hint for private key storage location |
| `replaced_by` | ForeignKey | No | Link to replacement certificate |
| `tenant` | ForeignKey | No | Optional tenant for multi-tenancy |
| `comments` | TextField | No | User comments |
| `tags` | ManyToMany | No | NetBox tags |

### Status Choices

| Value | Label | Description |
|-------|-------|-------------|
| `active` | Active | Certificate is valid and in use |
| `expired` | Expired | Validity period has ended |
| `replaced` | Replaced | Superseded by a newer certificate |
| `revoked` | Revoked | Certificate was revoked |
| `pending` | Pending | Awaiting deployment |

### Algorithm Choices

| Value | Label |
|-------|-------|
| `rsa` | RSA |
| `ecdsa` | ECDSA |
| `ed25519` | Ed25519 |

### Computed Properties

| Property | Type | Description |
|----------|------|-------------|
| `days_remaining` | Integer | Days until expiration (negative if expired) |
| `days_expired` | Integer | Days since expiration (0 if not expired) |
| `is_expired` | Boolean | True if certificate has expired |
| `is_expiring_soon` | Boolean | True if expiring within 30 days |
| `is_critical` | Boolean | True if expiring within 14 days |
| `expiry_status` | String | One of: ok, warning, critical, expired |

### Unique Constraint

Certificates are unique on `(serial_number, issuer)` combination.

## CertificateAssignment

Links certificates to devices, VMs, or services.

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `certificate` | ForeignKey | Yes | Reference to Certificate |
| `assigned_object_type` | ForeignKey | Yes | ContentType of target object |
| `assigned_object_id` | PositiveInteger | Yes | ID of target object |
| `is_primary` | BooleanField | Yes | Primary certificate flag (default: True) |
| `notes` | TextField | No | Assignment notes |
| `tags` | ManyToMany | No | NetBox tags |

### Supported Object Types

The `assigned_object` GenericForeignKey supports:
- `dcim.device` - Physical devices
- `virtualization.virtualmachine` - Virtual machines
- `ipam.service` - Services (ports)

### Unique Constraint

Assignments are unique on `(certificate, assigned_object_type, assigned_object_id)`.

### Validation

- Tenant boundary validation: If certificate has a tenant, target object must have same tenant or no tenant
- Duplicate prevention: Same certificate cannot be assigned to same object twice

## Entity Relationship Diagram

```
┌─────────────────────────────────────────┐
│              Certificate                │
├─────────────────────────────────────────┤
│ id                                      │
│ common_name                             │
│ serial_number                           │
│ fingerprint_sha256                      │
│ issuer                                  │
│ valid_from / valid_to                   │
│ sans (JSON)                             │
│ algorithm / key_size                    │
│ status                                  │
│ tenant_id (FK) ──────────────────────┐  │
│ replaced_by_id (FK, self-referential)│  │
└───────────────┬─────────────────────────┘
                │ 1
                │
                │ *
┌───────────────┴─────────────────────────┐
│         CertificateAssignment           │
├─────────────────────────────────────────┤
│ id                                      │
│ certificate_id (FK)                     │
│ assigned_object_type_id (FK)            │
│ assigned_object_id                      │
│ is_primary                              │
│ notes                                   │
└───────────────┬─────────────────────────┘
                │
                │ GenericForeignKey
                ▼
        ┌───────┴───────┐
        │               │
   ┌────┴────┐   ┌──────┴──────┐   ┌─────────┐
   │ Device  │   │VirtualMachine│   │ Service │
   └─────────┘   └─────────────┘   └─────────┘
```

## Database Tables

| Model | Table Name |
|-------|------------|
| Certificate | `netbox_ssl_certificate` |
| CertificateAssignment | `netbox_ssl_certificateassignment` |

## Migrations

Migrations are stored in `netbox_ssl/migrations/`. Run migrations with:

```bash
python manage.py migrate netbox_ssl
```
