# central-access

A Docker Compose setup for deploying Traefik as a central access point for reverse proxy and load balancing.

## Features

- Latest Traefik container image
- HTTP (port 80) and HTTPS (port 443) support
- Traefik dashboard accessible on port 8080
- Docker service discovery enabled
- Prometheus metrics support
- SSL certificate support

## Usage

1. Start the Traefik service:
   ```bash
   docker compose up -d
   ```

2. Access the Traefik dashboard at: http://traefik.localhost:8080

3. Stop the service:
   ```bash
   docker compose down
   ```

## Configuration

The setup includes:
- **Ports**: 80 (HTTP), 443 (HTTPS), 8080 (Dashboard)
- **Volumes**: Docker socket mounting for service discovery
- **Network**: Dedicated traefik-network for container communication

## Directory Structure

The compose file expects these directories (created automatically):
- `./traefik/` - Traefik configuration files
- `./certs/` - SSL certificates