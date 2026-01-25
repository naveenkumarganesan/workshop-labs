# Day 1: Docker Fundamentals
## Containerization and Docker Basics

---

# 🎯 Day 1 Objectives

- Understand microservices architecture
- Learn containerization concepts
- Compare containers vs virtual machines
- Install and configure Docker
- Master basic Docker commands
- Build and run your first containers

---

# Part 1: Introduction to Microservices

---

## What is Monolithic Architecture?

```
┌─────────────────────────────────────────┐
│           MONOLITHIC APPLICATION        │
├─────────────────────────────────────────┤
│  ┌─────────┐ ┌─────────┐ ┌─────────┐   │
│  │   UI    │ │ Business│ │  Data   │   │
│  │  Layer  │ │  Logic  │ │  Layer  │   │
│  └─────────┘ └─────────┘ └─────────┘   │
├─────────────────────────────────────────┤
│              Single Database            │
└─────────────────────────────────────────┘
```

### Characteristics:
- Single deployable unit
- Shared codebase
- Tightly coupled components
- Single database

---

## Problems with Monolithic Architecture

| Problem | Impact |
|---------|--------|
| 🐌 Slow deployment | Entire app redeploys for small changes |
| 🔗 Tight coupling | Changes affect entire system |
| 📈 Scaling issues | Can't scale individual components |
| 🛠️ Technology lock-in | Stuck with one tech stack |
| 👥 Team bottlenecks | Teams can't work independently |
| 🐛 Single point of failure | One bug can crash everything |

---

## What are Microservices?

```
┌──────────────────────────────────────────────────────┐
│                 MICROSERVICES ARCHITECTURE           │
├──────────────────────────────────────────────────────┤
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐ │
│  │  User   │  │  Order  │  │ Product │  │ Payment │ │
│  │ Service │  │ Service │  │ Service │  │ Service │ │
│  │  (Go)   │  │ (Java)  │  │(Node.js)│  │(Python) │ │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘ │
│       │            │            │            │       │
│  ┌────┴────┐  ┌────┴────┐  ┌────┴────┐  ┌────┴────┐ │
│  │   DB    │  │   DB    │  │   DB    │  │   DB    │ │
│  └─────────┘  └─────────┘  └─────────┘  └─────────┘ │
└──────────────────────────────────────────────────────┘
```

---

## Benefits of Microservices

| Benefit | Description |
|---------|-------------|
| 🚀 Independent deployment | Deploy services separately |
| 🔧 Technology flexibility | Use best tool for each job |
| 📈 Scalability | Scale only what's needed |
| 👥 Team autonomy | Teams own their services |
| 🛡️ Fault isolation | Failures are contained |
| 🔄 Faster development | Parallel development |

---

## Real-World Examples

### Netflix
- 700+ microservices
- Handles 2 billion+ requests daily
- Each service independently deployable

### Amazon
- Thousands of microservices
- Teams own entire service lifecycle
- "You build it, you run it"

### Uber
- 1000+ microservices
- Language polyglot (Go, Java, Python, Node.js)
- Location-based scaling

---

# Part 2: Containers Overview

---

## What is a Container?

> A container is a **lightweight, standalone, executable package** that includes everything needed to run a piece of software:
> - Code
> - Runtime
> - System tools
> - Libraries
> - Settings

```
┌─────────────────────────────┐
│        APPLICATION          │
├─────────────────────────────┤
│    Dependencies/Libraries   │
├─────────────────────────────┤
│      Runtime (Node, JVM)    │
├─────────────────────────────┤
│     Container Engine        │
└─────────────────────────────┘
```

---

## Containers vs Virtual Machines

```
    VIRTUAL MACHINES                    CONTAINERS
┌─────┬─────┬─────┐              ┌─────┬─────┬─────┐
│App A│App B│App C│              │App A│App B│App C│
├─────┼─────┼─────┤              ├─────┴─────┴─────┤
│Guest│Guest│Guest│              │  Container      │
│ OS  │ OS  │ OS  │              │  Runtime        │
├─────┴─────┴─────┤              ├─────────────────┤
│   Hypervisor    │              │   Host OS       │
├─────────────────┤              ├─────────────────┤
│   Host OS       │              │  Infrastructure │
├─────────────────┤              └─────────────────┘
│  Infrastructure │
└─────────────────┘
```

---

## Comparison Table

| Feature | Virtual Machines | Containers |
|---------|------------------|------------|
| **Size** | GBs (includes OS) | MBs (shares OS) |
| **Boot time** | Minutes | Seconds |
| **Performance** | ~5-10% overhead | Near native |
| **Isolation** | Complete (hardware level) | Process level |
| **Portability** | Limited | High |
| **Resource usage** | Heavy | Lightweight |
| **Density** | 10-20 VMs/host | 100s containers/host |

---

## Why Use Containers?

### 🎯 "It works on my machine" → "It works everywhere"

1. **Consistency** - Same environment everywhere
2. **Portability** - Run anywhere (laptop, server, cloud)
3. **Efficiency** - Better resource utilization
4. **Speed** - Fast startup and deployment
5. **Scalability** - Easy to scale up/down
6. **Isolation** - Dependencies don't conflict

---

# Part 3: Docker Basics

---

## What is Docker?

> Docker is an **open-source platform** for developing, shipping, and running applications in containers.

### Docker Components:
- **Docker Engine** - Runtime for containers
- **Docker CLI** - Command-line interface
- **Docker Desktop** - GUI for Windows/Mac
- **Docker Hub** - Container registry
- **Docker Compose** - Multi-container orchestration

---

## Docker Architecture

```
┌──────────────────────────────────────────────────────┐
│                    DOCKER CLIENT                      │
│                  docker build/run/pull                │
└────────────────────────┬─────────────────────────────┘
                         │ REST API
                         ▼
┌──────────────────────────────────────────────────────┐
│                    DOCKER HOST                        │
│  ┌────────────────┐    ┌───────────────────────────┐ │
│  │  Docker Daemon │    │      Containers           │ │
│  │    (dockerd)   │    │  ┌─────┐ ┌─────┐ ┌─────┐ │ │
│  └───────┬────────┘    │  │ C1  │ │ C2  │ │ C3  │ │ │
│          │             │  └─────┘ └─────┘ └─────┘ │ │
│          │             └───────────────────────────┘ │
│          │             ┌───────────────────────────┐ │
│          │             │        Images             │ │
│          └─────────────│  ┌─────┐ ┌─────┐ ┌─────┐ │ │
│                        │  │ I1  │ │ I2  │ │ I3  │ │ │
│                        │  └─────┘ └─────┘ └─────┘ │ │
│                        └───────────────────────────┘ │
└──────────────────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────┐
│                    REGISTRY                           │
│                  (Docker Hub)                         │
└──────────────────────────────────────────────────────┘
```

---

## Key Docker Concepts

### 🖼️ Image
- Read-only template with instructions
- Blueprint for containers
- Built in layers

### 📦 Container
- Running instance of an image
- Isolated environment
- Has its own filesystem, network, processes

### 📋 Dockerfile
- Text file with build instructions
- Defines how to create an image

### 🏪 Registry
- Storage for Docker images
- Docker Hub is the default public registry

---

## Docker Image Layers

```
┌─────────────────────────────────────┐
│  Layer 5: Copy app files            │  ← Your code
├─────────────────────────────────────┤
│  Layer 4: npm install               │  ← Dependencies
├─────────────────────────────────────┤
│  Layer 3: Set working directory     │  ← Configuration
├─────────────────────────────────────┤
│  Layer 2: Node.js runtime           │  ← Runtime
├─────────────────────────────────────┤
│  Layer 1: Base OS (Alpine Linux)    │  ← Base image
└─────────────────────────────────────┘
```

**Benefits of Layers:**
- Cached for faster builds
- Shared between images
- Only changed layers rebuilt

---

# Part 4: Docker Installation

---

## Installing Docker on Linux (Ubuntu)

```bash
# 1. Update package index
sudo apt-get update

# 2. Install prerequisites
sudo apt-get install -y \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

# 3. Add Docker's official GPG key
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
    sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# 4. Set up the repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 5. Install Docker Engine
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# 6. Add user to docker group (no sudo needed)
sudo usermod -aG docker $USER
```

---

## Installing Docker on Windows

### Prerequisites:
- Windows 10/11 64-bit (Pro, Enterprise, or Education)
- WSL 2 enabled
- Hardware virtualization enabled in BIOS

### Steps:
1. Download Docker Desktop from [docker.com](https://docker.com)
2. Run the installer
3. Enable WSL 2 integration
4. Restart computer
5. Launch Docker Desktop

### Verify Installation:
```powershell
docker --version
docker run hello-world
```

---

## Installing Docker on macOS

### Steps:
1. Download Docker Desktop for Mac
2. Drag to Applications folder
3. Launch Docker Desktop
4. Grant permissions when prompted

### Apple Silicon (M1/M2):
- Use ARM64 version
- Rosetta 2 for x86 emulation

### Verify:
```bash
docker --version
docker run hello-world
```

---

# Part 5: Basic Docker Commands

---

## Essential Docker Commands

### Image Commands
```bash
# List images
docker images

# Pull an image
docker pull nginx:latest

# Build an image
docker build -t myapp:1.0 .

# Remove an image
docker rmi nginx:latest

# Search Docker Hub
docker search nodejs
```

---

## Container Commands

```bash
# Run a container
docker run nginx

# Run in detached mode (background)
docker run -d nginx

# Run with port mapping
docker run -d -p 8080:80 nginx

# Run with name
docker run -d --name webserver -p 8080:80 nginx

# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Stop a container
docker stop webserver

# Start a container
docker start webserver

# Remove a container
docker rm webserver
```

---

## Interacting with Containers

```bash
# Execute command in running container
docker exec -it webserver bash

# View container logs
docker logs webserver

# Follow logs in real-time
docker logs -f webserver

# View container details
docker inspect webserver

# View resource usage
docker stats

# Copy files to/from container
docker cp myfile.txt webserver:/app/
docker cp webserver:/app/logs.txt ./
```

---

## Docker Run Options Explained

```bash
docker run [OPTIONS] IMAGE [COMMAND]
```

| Option | Description | Example |
|--------|-------------|---------|
| `-d` | Detached mode (background) | `docker run -d nginx` |
| `-p` | Port mapping | `-p 8080:80` |
| `-v` | Volume mount | `-v /host:/container` |
| `-e` | Environment variable | `-e NODE_ENV=production` |
| `--name` | Container name | `--name myapp` |
| `--rm` | Remove after exit | `--rm` |
| `-it` | Interactive + TTY | `-it ubuntu bash` |
| `--network` | Connect to network | `--network mynet` |

---

# Part 6: Building Containers

---

## Dockerfile Basics

```dockerfile
# Base image
FROM node:18-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy application code
COPY . .

# Expose port
EXPOSE 3000

# Start command
CMD ["npm", "start"]
```

---

## Dockerfile Instructions

| Instruction | Purpose | Example |
|-------------|---------|---------|
| `FROM` | Base image | `FROM node:18-alpine` |
| `WORKDIR` | Working directory | `WORKDIR /app` |
| `COPY` | Copy files | `COPY . .` |
| `ADD` | Copy + extract/download | `ADD app.tar.gz /app` |
| `RUN` | Execute command | `RUN npm install` |
| `ENV` | Set environment variable | `ENV NODE_ENV=production` |
| `EXPOSE` | Document port | `EXPOSE 3000` |
| `CMD` | Default command | `CMD ["npm", "start"]` |
| `ENTRYPOINT` | Fixed command | `ENTRYPOINT ["node"]` |
| `ARG` | Build-time variable | `ARG VERSION=1.0` |

---

## Building an Image

```bash
# Basic build
docker build -t myapp:1.0 .

# Build with different Dockerfile
docker build -f Dockerfile.prod -t myapp:prod .

# Build with build arguments
docker build --build-arg VERSION=2.0 -t myapp:2.0 .

# Build with no cache
docker build --no-cache -t myapp:1.0 .

# Build for specific platform
docker build --platform linux/amd64 -t myapp:1.0 .
```

---

## Dockerfile Best Practices

### 1. Use specific base image tags
```dockerfile
# ❌ Bad
FROM node:latest

# ✅ Good
FROM node:18.17-alpine
```

### 2. Order instructions by change frequency
```dockerfile
# Least changing first
COPY package*.json ./
RUN npm install

# Most changing last
COPY . .
```

### 3. Combine RUN commands
```dockerfile
# ❌ Bad - Creates multiple layers
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get clean

# ✅ Good - Single layer
RUN apt-get update && \
    apt-get install -y curl && \
    apt-get clean
```

---

## Multi-stage Builds

```dockerfile
# Build stage
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

**Benefits:**
- Smaller final image
- No build tools in production
- Faster deployments

---

# 📝 Day 1 Summary

## What We Learned:
1. ✅ Microservices architecture and its benefits
2. ✅ Container concepts and comparison with VMs
3. ✅ Docker architecture and components
4. ✅ Installing Docker on various platforms
5. ✅ Essential Docker commands
6. ✅ Building images with Dockerfiles

## Coming Up Tomorrow:
- Docker Compose for multi-container apps
- Container registries and Docker Hub
- CI/CD pipeline integration

---

# ❓ Questions?

## Resources:
- [Docker Documentation](https://docs.docker.com)
- [Docker Hub](https://hub.docker.com)
- [Play with Docker](https://labs.play-with-docker.com)
