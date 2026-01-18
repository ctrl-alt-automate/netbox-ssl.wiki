# API Reference

The NetBox SSL Plugin provides both REST API and GraphQL endpoints.

## REST API

### Authentication

Use NetBox API tokens for authentication:

```bash
curl -H "Authorization: Token YOUR_API_TOKEN" \
     http://localhost:8000/api/plugins/netbox-ssl/certificates/
```

### Endpoints

#### Certificates

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/plugins/netbox-ssl/certificates/` | List all certificates |
| POST | `/api/plugins/netbox-ssl/certificates/` | Create a certificate |
| GET | `/api/plugins/netbox-ssl/certificates/{id}/` | Get certificate details |
| PUT | `/api/plugins/netbox-ssl/certificates/{id}/` | Update a certificate |
| PATCH | `/api/plugins/netbox-ssl/certificates/{id}/` | Partial update |
| DELETE | `/api/plugins/netbox-ssl/certificates/{id}/` | Delete a certificate |

#### Assignments

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/plugins/netbox-ssl/assignments/` | List all assignments |
| POST | `/api/plugins/netbox-ssl/assignments/` | Create an assignment |
| GET | `/api/plugins/netbox-ssl/assignments/{id}/` | Get assignment details |
| PUT | `/api/plugins/netbox-ssl/assignments/{id}/` | Update an assignment |
| DELETE | `/api/plugins/netbox-ssl/assignments/{id}/` | Delete an assignment |

### Filtering

#### Certificate Filters

| Parameter | Type | Description |
|-----------|------|-------------|
| `common_name` | String | Filter by CN (exact or contains) |
| `status` | String | Filter by status (active, expired, replaced, revoked) |
| `tenant_id` | Integer | Filter by tenant |
| `issuer` | String | Filter by issuer |
| `valid_to__lt` | DateTime | Expiring before date |
| `valid_to__gt` | DateTime | Expiring after date |
| `tag` | String | Filter by tag slug |

#### Examples

```bash
# List active certificates
curl -H "Authorization: Token $TOKEN" \
     "http://localhost:8000/api/plugins/netbox-ssl/certificates/?status=active"

# List certificates expiring in next 30 days
curl -H "Authorization: Token $TOKEN" \
     "http://localhost:8000/api/plugins/netbox-ssl/certificates/?valid_to__lt=$(date -v+30d +%Y-%m-%d)"

# Filter by tenant
curl -H "Authorization: Token $TOKEN" \
     "http://localhost:8000/api/plugins/netbox-ssl/certificates/?tenant_id=1"
```

### Creating a Certificate

```bash
curl -X POST \
     -H "Authorization: Token $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{
       "common_name": "example.com",
       "serial_number": "01:23:45:67:89:AB",
       "issuer": "CN=Example CA",
       "valid_from": "2024-01-01T00:00:00Z",
       "valid_to": "2025-01-01T00:00:00Z",
       "fingerprint_sha256": "AA:BB:CC:...",
       "algorithm": "rsa",
       "key_size": 2048,
       "status": "active"
     }' \
     http://localhost:8000/api/plugins/netbox-ssl/certificates/
```

### Creating an Assignment

```bash
curl -X POST \
     -H "Authorization: Token $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{
       "certificate": 1,
       "assigned_object_type": "ipam.service",
       "assigned_object_id": 1,
       "is_primary": true
     }' \
     http://localhost:8000/api/plugins/netbox-ssl/assignments/
```

## GraphQL

### Querying Certificates

```graphql
query {
  certificate_list {
    id
    common_name
    serial_number
    issuer
    valid_from
    valid_to
    status
    days_remaining
    expiry_status
    tenant {
      name
    }
    sans
  }
}
```

### Querying with Filters

```graphql
query {
  certificate_list(filters: {status: "active"}) {
    id
    common_name
    valid_to
    assignments {
      id
      assigned_object {
        ... on ServiceType {
          name
          ports
        }
        ... on DeviceType {
          name
        }
        ... on VirtualMachineType {
          name
        }
      }
    }
  }
}
```

### Querying Assignments

```graphql
query {
  certificate_assignment_list {
    id
    certificate {
      common_name
    }
    assigned_object_type
    assigned_object_id
    is_primary
  }
}
```

### Single Certificate Query

```graphql
query {
  certificate(id: 1) {
    common_name
    serial_number
    fingerprint_sha256
    issuer
    issuer_chain
    valid_from
    valid_to
    sans
    algorithm
    key_size
    status
    private_key_location
    replaced_by {
      id
      common_name
    }
  }
}
```

## Webhook Support

The plugin triggers NetBox webhooks for:
- Certificate created
- Certificate updated
- Certificate deleted
- Assignment created
- Assignment updated
- Assignment deleted

Configure webhooks in **Admin > Webhooks**.
