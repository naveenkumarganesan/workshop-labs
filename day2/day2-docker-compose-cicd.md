# Day 2: Docker Compose & CI/CD
## Multi-Container Applications and Automation

---

# 🎯 Day 2 Objectives

- Master Docker Compose for multi-container apps
- Understand YAML file structure
- Work with container registries (Docker Hub)
- Integrate Docker with CI/CD pipelines
- Set up monitoring for containers

---

# 📝 Day 1 Quick Recap Quiz

1. What's the main difference between containers and VMs?
2. Which command runs a container in the background?
3. What instruction starts the Dockerfile?
4. How do you view logs of a running container?

---

# Part 1: Docker Compose Introduction

---

## Why Docker Compose?

### The Problem:
```bash
# Running a typical web application manually
docker network create myapp

docker run -d --name db \
  --network myapp \
  -e POSTGRES_PASSWORD=secret \
  postgres:14

docker run -d --name redis \
  --network myapp \
  redis:alpine

docker run -d --name api \
  --network myapp \
  -e DB_HOST=db \
  -e REDIS_HOST=redis \
  -p 3000:3000 \
  myapp-api:latest

docker run -d --name web \
  --network myapp \
  -p 80:80 \
  myapp-web:latest
```

### 😫 Too many commands to remember!

---

## What is Docker Compose?

> **Docker Compose** is a tool for defining and running multi-container Docker applications using a YAML file.

### Benefits:
- ✅ Single file defines entire application
- ✅ One command to start all services
- ✅ Automatic network creation
- ✅ Easy environment management
- ✅ Volume and dependency management

```bash
# Instead of 10+ commands:
docker compose up -d

# Tear down everything:
docker compose down
```

---

## Docker Compose Architecture

```
┌─────────────────────────────────────────────────────┐
│                 docker-compose.yml                   │
├─────────────────────────────────────────────────────┤
│  services:                                           │
│    ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ │
│    │   web   │ │   api   │ │   db    │ │  redis  │ │
│    └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘ │
│         │           │           │           │        │
│    ┌────┴───────────┴───────────┴───────────┴────┐  │
│    │              Docker Network                  │  │
│    └─────────────────────────────────────────────┘  │
│                                                      │
│    ┌─────────────────────────────────────────────┐  │
│    │              Volumes                         │  │
│    │   db-data      redis-data      uploads      │  │
│    └─────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

---

# Part 2: YAML File Structure

---

## YAML Basics

### Key-Value Pairs
```yaml
name: John
age: 30
active: true
```

### Lists
```yaml
fruits:
  - apple
  - banana
  - orange

# Or inline
colors: [red, green, blue]
```

### Nested Objects
```yaml
person:
  name: John
  address:
    city: New York
    zip: 10001
```

---

## Docker Compose YAML Structure

```yaml
# Version (optional in v2+)
version: "3.9"

# Services (containers)
services:
  web:
    image: nginx
    ports:
      - "80:80"
  
  api:
    build: ./api
    environment:
      - NODE_ENV=production

# Networks
networks:
  frontend:
  backend:

# Volumes
volumes:
  db-data:
  uploads:
```

---

## Service Configuration Options

```yaml
services:
  app:
    # Image to use
    image: node:18-alpine
    
    # Or build from Dockerfile
    build:
      context: ./app
      dockerfile: Dockerfile
      args:
        - NODE_ENV=production
    
    # Container name
    container_name: my-app
    
    # Port mapping
    ports:
      - "3000:3000"
    
    # Environment variables
    environment:
      - NODE_ENV=production
      - DB_HOST=database
    
    # Or use env file
    env_file:
      - .env
```

---

## More Service Options

```yaml
services:
  app:
    # Volume mounts
    volumes:
      - ./src:/app/src          # Bind mount
      - node_modules:/app/node_modules  # Named volume
    
    # Dependencies
    depends_on:
      - database
      - redis
    
    # Networks
    networks:
      - frontend
      - backend
    
    # Restart policy
    restart: unless-stopped
    
    # Resource limits
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
    
    # Health check
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
```

---

## Complete Docker Compose Example

```yaml
version: "3.9"

services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      - REACT_APP_API_URL=http://localhost:4000
    depends_on:
      - backend
    networks:
      - app-network

  backend:
    build: ./backend
    ports:
      - "4000:4000"
    environment:
      - DATABASE_URL=mongodb://db:27017/myapp
      - REDIS_URL=redis://cache:6379
    depends_on:
      - db
      - cache
    networks:
      - app-network
    volumes:
      - uploads:/app/uploads

  db:
    image: mongo:6
    volumes:
      - db-data:/data/db
    networks:
      - app-network

  cache:
    image: redis:alpine
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

volumes:
  db-data:
  uploads:
```

---

# Part 3: Docker Compose Commands

---

## Essential Commands

```bash
# Start services
docker compose up

# Start in background
docker compose up -d

# Build and start
docker compose up --build

# Stop services
docker compose stop

# Stop and remove containers, networks
docker compose down

# Stop and remove everything including volumes
docker compose down -v

# View running services
docker compose ps

# View logs
docker compose logs

# Follow logs
docker compose logs -f

# Logs for specific service
docker compose logs -f backend
```

---

## More Useful Commands

```bash
# Scale services
docker compose up -d --scale worker=3

# Execute command in service
docker compose exec backend sh

# Run one-off command
docker compose run backend npm test

# Restart services
docker compose restart

# Pull latest images
docker compose pull

# Build without cache
docker compose build --no-cache

# View configuration
docker compose config

# List images used
docker compose images
```

---

# Part 4: Container Registries

---

## What is a Container Registry?

> A container registry is a **repository for storing and distributing container images**.

### Popular Registries:
- **Docker Hub** - Default public registry
- **GitHub Container Registry** (ghcr.io)
- **Amazon ECR** - AWS registry
- **Google Container Registry** (gcr.io)
- **Azure Container Registry**
- **Harbor** - Open source private registry

---

## Docker Hub

```
┌─────────────────────────────────────────────────────┐
│                    DOCKER HUB                        │
├─────────────────────────────────────────────────────┤
│  Official Images        │   User Repositories       │
│  ┌─────────────────┐   │   ┌─────────────────┐     │
│  │ nginx           │   │   │ username/myapp  │     │
│  │ node            │   │   │ company/backend │     │
│  │ postgres        │   │   │ team/frontend   │     │
│  │ redis           │   │   └─────────────────┘     │
│  │ python          │   │                           │
│  └─────────────────┘   │   Private Repos (paid)    │
└─────────────────────────────────────────────────────┘
```

---

## Working with Docker Hub

### Login
```bash
docker login
# Enter username and password
```

### Tag Image
```bash
# Format: username/repository:tag
docker tag myapp:latest username/myapp:latest
docker tag myapp:latest username/myapp:1.0.0
```

### Push Image
```bash
docker push username/myapp:latest
docker push username/myapp:1.0.0
```

### Pull Image
```bash
docker pull username/myapp:latest
```

---

## Image Naming Convention

```
[registry/]repository[:tag]

Examples:
nginx                          # Official image, latest tag
nginx:1.24                     # Official image, specific version
username/myapp:latest          # User image on Docker Hub
username/myapp:v1.2.3          # Semantic versioning
ghcr.io/org/app:main          # GitHub Container Registry
123456789.dkr.ecr.us-east-1.amazonaws.com/myapp:latest  # AWS ECR
```

### Tag Best Practices:
- Use semantic versioning (v1.2.3)
- Use git commit SHA for traceability
- Always have a `latest` tag
- Use meaningful tags (prod, staging, dev)

---

# Part 5: CI/CD Integration

---

## What is CI/CD?

```
┌─────────────────────────────────────────────────────────────┐
│                     CI/CD PIPELINE                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│   ┌──────┐    ┌──────┐    ┌──────┐    ┌──────┐    ┌──────┐ │
│   │ Code │ -> │Build │ -> │ Test │ -> │Deploy│ -> │Monitor│ │
│   │ Push │    │Image │    │      │    │      │    │       │ │
│   └──────┘    └──────┘    └──────┘    └──────┘    └──────┘ │
│                                                              │
│   [    Continuous Integration    ][Continuous Deployment   ] │
└─────────────────────────────────────────────────────────────┘
```

### CI (Continuous Integration):
- Automatically build and test code on every push
- Catch bugs early

### CD (Continuous Deployment):
- Automatically deploy to staging/production
- Fast, reliable releases

---

## GitHub Actions for Docker

### Workflow File: `.github/workflows/docker.yml`

```yaml
name: Docker CI/CD

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: |
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:latest
            ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

---

## Multi-Service CI/CD Pipeline

```yaml
name: Full Stack CI/CD

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run tests
        run: |
          docker compose -f docker-compose.test.yml up --build --abort-on-container-exit
          docker compose -f docker-compose.test.yml down

  build-frontend:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build Frontend
        uses: docker/build-push-action@v5
        with:
          context: ./frontend
          push: true
          tags: ghcr.io/${{ github.repository }}/frontend:${{ github.sha }}

  build-backend:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build Backend
        uses: docker/build-push-action@v5
        with:
          context: ./backend
          push: true
          tags: ghcr.io/${{ github.repository }}/backend:${{ github.sha }}

  deploy:
    needs: [build-frontend, build-backend]
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to server
        run: |
          # SSH and deploy commands
          echo "Deploying version ${{ github.sha }}"
```

---

# Part 6: Container Monitoring

---

## Why Monitor Containers?

- 📊 Resource usage (CPU, memory, network)
- 🔍 Application performance
- 🚨 Alert on issues
- 📈 Capacity planning
- 🐛 Debugging problems

---

## Basic Docker Monitoring

```bash
# Real-time resource usage
docker stats

# Container details
docker inspect <container>

# View logs
docker logs -f <container>

# System-wide info
docker system df
docker system info
```

---

## Prometheus + Grafana Stack

```yaml
# docker-compose.monitoring.yml
version: "3.9"

services:
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3001:3000"
    volumes:
      - grafana-data:/var/lib/grafana
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    ports:
      - "8080:8080"
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro

volumes:
  prometheus-data:
  grafana-data:
```

---

## Prometheus Configuration

```yaml
# prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']

  - job_name: 'node-app'
    static_configs:
      - targets: ['app:3000']
```

---

# 📝 Day 2 Summary

## What We Learned:
1. ✅ Docker Compose for multi-container applications
2. ✅ YAML file structure and syntax
3. ✅ Container registries and Docker Hub
4. ✅ Pushing/pulling images
5. ✅ CI/CD pipeline integration with GitHub Actions
6. ✅ Container monitoring basics

## Coming Up Tomorrow:
- Introduction to Kubernetes
- Kubernetes architecture
- Deploying apps to Kubernetes

---

# ❓ Questions?

## Hands-on Labs Today:
- Lab 2 (Part 2): Backend containerization
- Lab 3: Docker Compose full stack
- Lab 4: GitHub Actions CI/CD
- Lab 5: Monitoring setup
