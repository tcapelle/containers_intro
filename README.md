# Introduction to Docker Containers

A hands-on introduction to containerization with Docker and DevPod.

## Learning Path

### Core (1 hour)
| Section | Time | Description |
|---------|------|-------------|
| 1. What is a Container? | 5 min | Concepts and terminology |
| 2. Essential Commands | 10 min | Run, stop, inspect containers |
| 3. Writing a Dockerfile | 10 min | Build your own images |
| 4. Hands-on: Flask App | 15 min | Build and run a web app |
| 5. DevPod & Dev Containers | 15 min | Containerized dev environments |
| 6. Useful Extras | 5 min | Volumes, env vars, cleanup |

### Optional Deep Dives
| Section | Description |
|---------|-------------|
| 7. Dockerfile Best Practices | Layer caching, multi-stage builds |
| 8. Docker Compose | Multi-container applications |
| 9. Networking | Container networks, service discovery |

---

## Prerequisites

- Docker installed ([Install Docker](https://docs.docker.com/get-docker/))
- DevPod installed (`brew install devpod` or [devpod.sh](https://devpod.sh/))

```bash
docker --version
docker run hello-world
```

---

## 1. What is a Container?

A container packages code + runtime + dependencies into a single unit that runs anywhere.

| Containers | Virtual Machines |
|------------|------------------|
| Share host OS kernel | Run full OS |
| Lightweight (MBs) | Heavy (GBs) |
| Start in seconds | Start in minutes |

**Key concepts:**
- **Image**: Blueprint/snapshot (read-only)
- **Container**: Running instance of an image
- **Dockerfile**: Instructions to build an image
- **Registry**: Image repository (Docker Hub, GitHub Container Registry)

---

## 2. Essential Commands

```bash
# Pull and run an image
docker pull python:3.12
docker run python:3.12 python --version

# Run interactively
docker run -it python:3.12 bash

# Run with port mapping (host:container)
docker run -p 8080:80 nginx

# Run in background
docker run -d --name mynginx nginx

# List containers
docker ps          # running
docker ps -a       # all

# Manage containers
docker stop mynginx
docker rm mynginx
docker logs mynginx

# Shell into running container
docker exec -it mynginx bash
```

---

## 3. Writing a Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["python", "app.py"]
```

**Build and run:**
```bash
docker build -t myapp .
docker run -p 5000:5000 myapp
```

**Tip:** Copy requirements first for better caching—dependencies change less often than code.

**.dockerignore** (exclude from build):
```
.git
__pycache__
.env
.venv
```

---

## 4. Hands-on: Flask App

Build and run the Flask app in `example-app/`:

```bash
cd example-app
docker build -t flask-app .
docker run -p 5000:5000 flask-app
```

Visit http://localhost:5000

---

## 5. DevPod & Dev Containers

DevPod runs containerized dev environments on any infrastructure—local Docker, SSH servers, or cloud.

### Why?
- Consistent environments across the team
- No "works on my machine" problems
- Quick onboarding—just run `devpod up`

### Dev Container Structure

```
myproject/
├── .devcontainer/
│   ├── devcontainer.json
│   └── Dockerfile
└── src/
```

### devcontainer.json

```json
{
    "name": "Python Dev",
    "build": { "dockerfile": "Dockerfile" },
    "features": {
        "ghcr.io/devcontainers/features/git:1": {}
    },
    "customizations": {
        "vscode": {
            "extensions": ["ms-python.python", "charliermarsh.ruff"]
        }
    },
    "postCreateCommand": "pip install -r requirements.txt",
    "forwardPorts": [5000]
}
```

### DevPod Commands

```bash
# Start dev environment (opens in VS Code)
devpod up ./example-devpod --ide vscode

# From a git repo
devpod up github.com/user/repo --ide vscode

# List workspaces
devpod list

# SSH into workspace
devpod ssh example-devpod

# Stop/delete
devpod stop example-devpod
devpod delete example-devpod
```

### Using Remote Providers

```bash
# Add SSH provider
devpod provider add ssh

# Run on remote machine
devpod up ./my-project --provider ssh
```

### Hands-on: Try DevPod

```bash
devpod up ./example-devpod --ide vscode
```

---

## 6. Useful Extras

### Volumes (persist data)
```bash
docker run -v $(pwd)/data:/app/data myapp
```

### Environment Variables
```bash
docker run -e API_KEY=secret myapp
docker run --env-file .env myapp
```

### Cleanup
```bash
docker system prune -a   # remove unused images/containers
```

---

# Optional Deep Dives

## 7. Dockerfile Best Practices

### Layer Caching

Docker caches each layer. Order instructions from least to most frequently changing:

```dockerfile
# Good: dependencies change less often than code
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .

# Bad: code changes invalidate dependency cache
COPY . .
RUN pip install -r requirements.txt
```

### Multi-stage Builds

Reduce final image size by using build stages:

```dockerfile
# Build stage
FROM python:3.12 AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user -r requirements.txt

# Production stage
FROM python:3.12-slim
WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY . .
ENV PATH=/root/.local/bin:$PATH
CMD ["python", "app.py"]
```

### Use Specific Tags

```dockerfile
# Good: pinned version
FROM python:3.12.1-slim

# Bad: can change unexpectedly
FROM python:latest
```

---

## 8. Docker Compose

For multi-container applications, define services in `docker-compose.yml`:

```yaml
services:
  web:
    build: .
    ports:
      - "8000:8000"
    volumes:
      - .:/app
    depends_on:
      - db
    environment:
      - DATABASE_URL=postgres://db:5432/mydb

  db:
    image: postgres:15
    volumes:
      - pgdata:/var/lib/postgresql/data
    environment:
      - POSTGRES_DB=mydb
      - POSTGRES_PASSWORD=secret

volumes:
  pgdata:
```

### Commands

```bash
docker compose up        # start services
docker compose up -d     # start in background
docker compose down      # stop services
docker compose logs -f   # view logs
docker compose down -v   # stop and remove volumes
```

### Dev Container with Compose

For projects needing multiple services (app + database):

```json
{
    "name": "Python + Postgres",
    "dockerComposeFile": "docker-compose.yml",
    "service": "app",
    "workspaceFolder": "/workspace",
    "forwardPorts": [5000, 5432]
}
```

---

## 9. Networking

### Port Mapping
```bash
# Map host port 8080 to container port 80
docker run -p 8080:80 nginx

# Map to specific interface
docker run -p 127.0.0.1:8080:80 nginx
```

### Container Networks

Containers on the same network can reach each other by name:

```bash
# Create a network
docker network create mynetwork

# Run containers on the same network
docker run -d --name db --network mynetwork postgres
docker run -d --name web --network mynetwork myapp

# From 'web' container, connect to: postgres://db:5432
```

### List and Inspect Networks
```bash
docker network ls
docker network inspect mynetwork
```

---

## Quick Reference

| Command | Description |
|---------|-------------|
| `docker build -t name .` | Build image |
| `docker run -p 8080:80 image` | Run with port mapping |
| `docker run -it image bash` | Run interactively |
| `docker run -d --name x image` | Run in background |
| `docker ps` | List running containers |
| `docker stop/rm name` | Stop/remove container |
| `docker logs name` | View logs |
| `docker exec -it name bash` | Shell into container |
| `docker compose up -d` | Start compose services |
| `docker compose down` | Stop compose services |
| `devpod up ./project --ide vscode` | Start dev container |
| `devpod list` | List workspaces |
| `devpod ssh name` | SSH into workspace |

---

## Resources

- [Docker Docs](https://docs.docker.com/)
- [Dockerfile Reference](https://docs.docker.com/engine/reference/builder/)
- [Docker Compose Reference](https://docs.docker.com/compose/compose-file/)
- [DevPod](https://devpod.sh/)
- [Dev Containers Spec](https://containers.dev/)
- [Dev Container Features](https://containers.dev/features)
