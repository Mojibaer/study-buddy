# Server Setup

## Overview

Study Buddy runs on a Strato VPS. Backend, frontend, and infrastructure services (PostgreSQL, Redis, Weaviate, MinIO) run as Docker containers behind Nginx. Production is the only environment on the server.

## Server Layout

```
/home/studybuddy/
├── production/  # Production checkout and compose stack
└── shared/      # Checkout used for the MinIO stack
```

## Infrastructure Services

PostgreSQL, Redis, and Weaviate run via Docker Compose. MinIO runs from its own compose file. See [docker/server/](../docker/server/) for the compose files.

```bash
# PostgreSQL, Redis, Weaviate
docker compose -f docker/server/prod/docker-compose.yml up -d

# MinIO (shared object storage)
docker compose -f docker/server/minio/docker-compose.yml up -d
```

## Secrets

All secrets are managed via [Infisical](https://infisical.com/). The backend reads secrets at runtime via the Infisical CLI or SDK. Contact a maintainer for project access.

## Deployment

Deployments are triggered automatically via GitHub Actions:

- **GitHub Release (published)** → deploys to Production
- **Manual run** of the `Deploy` workflow on `main` → deploys to Production

To release to Production: create a tag on `main` and publish a GitHub Release from it.

Required GitHub Secrets:

| Secret | Description |
|---|---|
| `SERVER_HOST` | Server IP or hostname |
| `SERVER_USER` | SSH user |
| `DEPLOY_SSH_KEY` | Private SSH key for deployment, restricted on the server to `~/.local/bin/deploy-studybuddy.sh` |

## Logs and Restarts

```bash
docker logs -f studybuddy-backend
docker restart studybuddy-backend
```

## Nginx

Nginx acts as a reverse proxy, routing `/api` to the backend and `/` to the frontend. SSL is handled by Certbot.

## Firewall

```bash
sudo ufw status
# 22/tcp   — SSH
# 80/tcp   — HTTP (redirects to HTTPS)
# 443/tcp  — HTTPS
```
