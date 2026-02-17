---
summary: "Step-by-step guide for deploying your OpenClaw fork on a self-hosted server with Docker"
read_when:
  - You want to deploy your own fork of OpenClaw on a VPS or dedicated server
  - You want a workflow for syncing upstream updates into your fork
title: "Self-Hosted Fork (Docker)"
---

# Self-Hosted Fork Deployment (Docker)

This guide covers the full workflow for deploying **your own fork** of OpenClaw on a self-hosted server using Docker, while keeping the ability to pull upstream updates.

## Architecture

```
[Original repo (upstream)] --> [Your fork on GitHub (origin)] --> [Your server (Docker)]
```

- **upstream** — the original OpenClaw repository
- **origin** — your fork on GitHub
- **server** — your production instance running in Docker

## Part 1: Prepare the fork and Git remotes

On your local machine:

```bash
# Clone your fork
git clone https://github.com/<your-user>/openclaw-jarvis.git
cd openclaw-jarvis

# Add the original repository as upstream
git remote add upstream https://github.com/openclaw/openclaw.git

# Verify remotes
git remote -v
# origin    https://github.com/<your-user>/openclaw-jarvis.git (fetch/push)
# upstream  https://github.com/openclaw/openclaw.git (fetch/push)
```

## Part 2: Prepare the server

### Requirements

- Linux (Ubuntu 22.04+ / Debian 12+ recommended)
- 2 GB+ RAM (4 GB recommended)
- Docker Engine + Docker Compose v2
- Git

### Install Docker (if not already installed)

```bash
sudo apt update && sudo apt upgrade -y
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker

# Verify
docker --version
docker compose version
```

## Part 3: Deploy on the server

### Clone and configure

```bash
# Clone your fork on the server
git clone https://github.com/<your-user>/openclaw-jarvis.git
cd openclaw-jarvis

# Optionally add upstream for tracking
git remote add upstream https://github.com/openclaw/openclaw.git

# Create .env from example
cp .env.example .env
```

### Edit `.env` — set required values

```bash
# Generate a random gateway token
OPENCLAW_GATEWAY_TOKEN=$(openssl rand -hex 32)

# At least one LLM provider API key
ANTHROPIC_API_KEY=sk-ant-...
# or
OPENAI_API_KEY=sk-...
```

### Run the setup script (recommended)

```bash
./docker-setup.sh
```

This script:

- Builds the Docker image
- Runs the interactive onboarding wizard
- Generates a gateway token (if not set)
- Writes config to `~/.openclaw/`
- Starts the gateway via Docker Compose

### Or deploy manually

```bash
# Build the image
docker build -t openclaw:local -f Dockerfile .

# Run onboarding
docker compose run --rm openclaw-cli onboard --no-install-daemon

# Start the gateway
docker compose up -d openclaw-gateway
```

### Verify

```bash
# Container status
docker compose ps

# Logs
docker compose logs -f openclaw-gateway

# Health check
docker compose exec openclaw-gateway node dist/index.js health --token "$OPENCLAW_GATEWAY_TOKEN"
```

### Access the Web UI

Open `http://<SERVER_IP>:18789/` in your browser and paste the `OPENCLAW_GATEWAY_TOKEN` from `.env` into Settings.

## Part 4: Channel setup (optional)

```bash
# WhatsApp (QR code)
docker compose run --rm openclaw-cli channels login

# Telegram
docker compose run --rm openclaw-cli channels add --channel telegram --token "<BOT_TOKEN>"

# Discord
docker compose run --rm openclaw-cli channels add --channel discord --token "<BOT_TOKEN>"
```

See the channel-specific docs for details: [WhatsApp](/channels/whatsapp), [Telegram](/channels/telegram), [Discord](/channels/discord).

## Part 5: Pulling upstream updates into your fork

This is the key workflow for keeping your fork up to date with the original project.

**On your local machine:**

```bash
# Switch to main
git checkout main

# Fetch latest from the original repo
git fetch upstream

# Merge upstream changes into your main
git merge upstream/main

# Resolve conflicts if any, then push to your fork
git push origin main
```

Alternatively, use `git rebase upstream/main` for a cleaner history (but be careful with shared branches).

## Part 6: Updating the production server

**On the server:**

```bash
cd ~/openclaw-jarvis

# Pull latest from your fork
git pull origin main

# Rebuild the Docker image
docker build -t openclaw:local -f Dockerfile .

# Restart the gateway
docker compose down
docker compose up -d openclaw-gateway

# Verify
docker compose logs --tail=30 openclaw-gateway
```

### One-liner update script

Save this as `~/update-openclaw.sh`:

```bash
#!/bin/bash
set -euo pipefail
cd ~/openclaw-jarvis
git pull origin main
docker build -t openclaw:local -f Dockerfile .
docker compose down
docker compose up -d openclaw-gateway
echo "Updated and restarted."
docker compose logs --tail=20 openclaw-gateway
```

```bash
chmod +x ~/update-openclaw.sh
```

## Part 7: Full development workflow

```
1. Develop (local machine)
   ├── git checkout -b feature/my-change
   ├── <make changes>
   ├── git commit && git push origin feature/my-change
   └── Merge into main via pull request

2. Pull upstream updates
   ├── git fetch upstream
   ├── git merge upstream/main
   └── git push origin main

3. Deploy to server
   ├── SSH into server
   ├── git pull origin main
   └── docker build + docker compose down/up
```

## Reference

### Important paths on the server

| Path | Contents |
|---|---|
| `~/.openclaw/` | Configuration, state, data |
| `~/.openclaw/workspace/` | Agent workspace |
| `~/.openclaw/openclaw.json` | Main config file |
| `.env` (repo root) | Environment variables |

### Useful commands

```bash
# Dashboard URL
docker compose run --rm openclaw-cli dashboard --no-open

# List devices
docker compose run --rm openclaw-cli devices list

# Diagnostics
docker compose run --rm openclaw-cli doctor

# Stop
docker compose down

# Full restart with volume cleanup
docker compose down -v && docker compose up -d openclaw-gateway
```

### Ports

| Port | Purpose |
|---|---|
| 18789 | Gateway WebSocket + Web UI |
| 18790 | Bridge |

### Permissions

The Docker image runs as `node` (uid 1000). If you see permission errors:

```bash
sudo chown -R 1000:1000 ~/.openclaw ~/.openclaw/workspace
```

See the main [Docker guide](/install/docker) for advanced options (extra mounts, home volume persistence, apt packages, browser automation).
