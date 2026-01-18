# Development

This guide covers setting up a development environment and contributing to the NetBox SSL Plugin.

## Development Environment

### Prerequisites

- Python 3.10+
- Docker & Docker Compose
- Git
- (Optional) Nix with direnv for reproducible environment

### Quick Start

```bash
# Clone the repository
git clone https://github.com/ctrl-alt-automate/netbox-ssl.git
cd netbox-ssl

# Start development environment
docker compose up -d

# View logs
docker compose logs -f netbox

# Access NetBox at http://localhost:8000
# Login: admin / admin
```

### Testing Different NetBox Versions

```bash
# NetBox 4.5 (default)
docker compose up -d

# NetBox 4.4
NETBOX_VERSION=v4.4 docker compose up -d
```

## Project Structure

```
netbox-ssl/
├── netbox_ssl/              # Django app package
│   ├── models/              # Database models
│   ├── views/               # List, Detail, Edit views
│   ├── tables/              # NetBox tables
│   ├── forms/               # Django forms
│   ├── filtersets/          # Filter definitions
│   ├── api/                 # REST API
│   │   ├── serializers.py
│   │   ├── views.py
│   │   └── urls.py
│   ├── graphql/             # GraphQL schema
│   ├── templates/           # HTML templates
│   ├── utils/               # Utilities (parser, etc.)
│   └── migrations/          # Database migrations
├── tests/                   # Test suite
├── scripts/                 # Helper scripts
├── .github/workflows/       # CI/CD
└── docker-compose.yml       # Development environment
```

## Running Tests

### Unit Tests (Local)

Unit tests run without NetBox:

```bash
python -m pytest tests/test_parser.py tests/test_models.py -v -p no:django
```

### Integration Tests (Docker)

Integration tests require NetBox:

```bash
# Install pytest in container
docker compose exec netbox bash -c \
    "curl -sS https://bootstrap.pypa.io/get-pip.py | /opt/netbox/venv/bin/python"
docker compose exec netbox /opt/netbox/venv/bin/pip install pytest

# Copy tests and run
docker cp tests/. $(docker compose ps -q netbox):/tmp/plugin_tests/
docker compose exec netbox /opt/netbox/venv/bin/python -m pytest /tmp/plugin_tests/ -v
```

### Django System Checks

```bash
docker compose exec netbox python manage.py check --tag netbox_ssl
```

## Code Quality

### Linting with Ruff

```bash
# Check for issues
ruff check netbox_ssl/

# Auto-fix issues
ruff check --fix netbox_ssl/

# Format check
ruff format --check netbox_ssl/

# Auto-format
ruff format netbox_ssl/
```

### Configuration

Ruff is configured in `pyproject.toml`:

```toml
[tool.ruff]
line-length = 120
target-version = "py310"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "C4", "SIM"]
```

## Creating Test Data

Use the test data script to create sample objects:

```bash
docker compose exec netbox python manage.py shell \
    -c "exec(open('/opt/netbox/netbox/netbox_ssl/scripts/create_test_data.py').read())"
```

This creates:
- Tenants (Production, Development)
- Sites, Device Types, Roles
- Devices and Virtual Machines
- Services on devices/VMs

## Making Changes

### Database Migrations

After modifying models:

```bash
docker compose exec netbox python manage.py makemigrations netbox_ssl
docker compose exec netbox python manage.py migrate netbox_ssl
```

### Template Changes

Templates hot-reload. If changes don't appear:

```bash
docker compose restart netbox
```

## Contributing

### Workflow

1. Fork the repository
2. Create a feature branch from `dev`
3. Make your changes
4. Run tests and linting
5. Submit a pull request to `dev`

### Branch Strategy

- `main` - Stable releases only
- `dev` - Development branch (default for PRs)
- `feature/*` - Feature branches

### Commit Messages

Follow conventional commits:

```
feat: add certificate renewal notification
fix: correct expiry calculation for leap years
docs: update API documentation
test: add tests for assignment validation
ci: improve CI workflow performance
```

### Pull Request Guidelines

- Include tests for new functionality
- Update documentation if needed
- Ensure CI passes
- Request review from maintainers

## Release Process

1. Merge `dev` into `main`
2. Create a git tag: `git tag v0.1.0`
3. Push tag: `git push origin v0.1.0`
4. CI will publish to PyPI (if configured)

## Troubleshooting

### Container Issues

```bash
# Restart containers
docker compose restart

# Rebuild from scratch
docker compose down -v
docker compose up -d --build

# View all logs
docker compose logs
```

### Database Issues

```bash
# Reset migrations
docker compose exec netbox python manage.py migrate netbox_ssl zero
docker compose exec netbox python manage.py migrate netbox_ssl
```

### Import Issues

If imports fail in tests:
- Ensure Django is set up before importing models
- Check that `DJANGO_SETTINGS_MODULE` is set
