# 🚀 Traefik Local Development Proxy

A robust, scalable local development infrastructure using Docker and Traefik. This setup provides automatic routing and native HTTPS for all your local projects without touching the `hosts` file.

## ✨ Features

- **Dynamic Routing:** Spin up new projects instantly. Traefik auto-detects containers using Docker labels.
- **Full HTTPS:** Automatic wildcard SSL certificates (`*.dev.localhost`) using `mkcert`.
- **Auto-Redirect:** Forwards all HTTP traffic on port 80 to HTTPS on port 443 automatically.
- **Stack Agnostic:** Works perfectly with Laravel Sail, raw PHP, React, TypeScript, or any Dockerized application.

## 🛠️ Prerequisites

- Docker & Docker Compose
- `mkcert` installed on your host machine

## 🚦 Quick Start

1. **Generate your wildcard certificate:**
   Navigate to the `certs` directory and run:
   `mkcert -cert-file wildcard.pem -key-file wildcard-key.pem "*.dev.localhost"`

2. **Start the proxy:**
   Run the following command at the root of this repository:
   `docker compose up -d`

3. **Connect a project:**
   In your project's `compose.yaml` (e.g., a Laravel or React app), attach it to the `traefik-network` and add the required labels:

   ```yaml
   labels:
     - "traefik.enable=true"
     - "traefik.http.routers.myproject.rule=Host(`myproject.dev.localhost`)"
     - "traefik.http.routers.myproject.entrypoints=websecure"
     - "traefik.http.routers.myproject.tls=true"
     - "traefik.docker.network=traefik-network"
   ```
