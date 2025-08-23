# central-access

A Docker Compose setup for deploying Traefik as a central access point for reverse proxy and load balancing.

## Features

- Traefik v3.0 container image (stable version for production)
- HTTP (port 80) and HTTPS (port 443) support
- Secure Traefik dashboard accessible on port 8080 via HTTPS
- Docker service discovery enabled
- Prometheus metrics support
- SSL certificate support
- Production-ready security configuration

## Usage

1. Start the Traefik service:
   ```bash
   docker compose up -d
   ```

2. Access the Traefik dashboard at: https://traefik.localhost (or https://your-custom-hostname if using TRAEFIK_HOSTNAME)

3. Stop the service:
   ```bash
   docker compose down
   ```

## Configuration

The setup includes:
- **Ports**: 80 (HTTP), 443 (HTTPS), 8080 (Dashboard)
- **Security**: TLS-enabled dashboard, production-ready API configuration
- **Volumes**: Docker socket mounting for service discovery
- **Network**: Dedicated traefik-network for container communication
- **Environment Variables**: TRAEFIK_HOSTNAME for customizable dashboard hostname

### Environment Variables

- `TRAEFIK_HOSTNAME`: Dashboard hostname (default: traefik.localhost)

Example with custom hostname:
```bash
TRAEFIK_HOSTNAME=mydomain.local docker compose up -d
# Access at: https://mydomain.local
```

## Directory Structure

The compose file expects these directories (created automatically):
- `./traefik/` - Traefik configuration files
- `./certs/` - SSL certificates