# Lab 1: Docker Commands
## Experiment on Docker Commands (build, push, list images, logs, bash)

---

## 🎯 Objectives

By the end of this lab, you will be able to:
- Use essential Docker commands
- Build Docker images
- Push images to Docker Hub
- View and manage containers and images
- Access container logs and shell

---

## Prerequisites

- Docker installed on your machine
- Docker Hub account (free)
- Terminal/Command Prompt access

---

## Part 1: Basic Docker Commands

### 1.1 Verify Docker Installation

```bash
# Check Docker version
docker --version

# Check Docker info
docker info

# Test Docker with hello-world
docker run hello-world
```

### 1.2 Working with Images

```bash
# List all images
docker images

# Pull an image from Docker Hub
docker pull nginx:latest

# Pull a specific version
docker pull nginx:1.24-alpine

# List images again
docker images

# Search for images on Docker Hub
docker search node
```

### 1.3 Image Management

```bash
# View image details
docker inspect nginx:latest

# View image history (layers)
docker history nginx:latest

# Remove an image
docker rmi nginx:1.24-alpine

# Remove unused images
docker image prune
```

---

## Part 2: Running Containers

### 2.1 Basic Container Operations

```bash
# Run a container (foreground)
docker run nginx

# Press Ctrl+C to stop

# Run in detached mode (background)
docker run -d nginx

# Run with a custom name
docker run -d --name my-nginx nginx

# List running containers
docker ps

# List all containers (including stopped)
docker ps -a
```

### 2.2 Port Mapping

```bash
# Run with port mapping
docker run -d --name web -p 8080:80 nginx

# Access in browser: http://localhost:8080

# Run with multiple ports
docker run -d --name web2 -p 8081:80 -p 8443:443 nginx
```

### 2.3 Container Lifecycle

```bash
# Stop a container
docker stop my-nginx

# Start a stopped container
docker start my-nginx

# Restart a container
docker restart my-nginx

# Pause a container
docker pause my-nginx

# Unpause
docker unpause my-nginx

# Remove a stopped container
docker rm my-nginx

# Force remove a running container
docker rm -f web
```

---

## Part 3: Container Logs

### 3.1 Viewing Logs

```bash
# Start a container for logging demo
docker run -d --name webserver -p 8080:80 nginx

# Generate some traffic
curl http://localhost:8080
curl http://localhost:8080/test
curl http://localhost:8080

# View logs
docker logs webserver

# Follow logs in real-time
docker logs -f webserver

# Show last N lines
docker logs --tail 10 webserver

# Show logs with timestamps
docker logs -t webserver

# Show logs since a time
docker logs --since 1m webserver
```

### 3.2 Log Exercise

Open a second terminal:
```bash
# Terminal 1: Follow logs
docker logs -f webserver

# Terminal 2: Generate traffic
for i in {1..10}; do curl http://localhost:8080; done
```

---

## Part 4: Accessing Container Shell (Bash)

### 4.1 Execute Commands in Running Containers

```bash
# Execute a single command
docker exec webserver cat /etc/nginx/nginx.conf

# Start an interactive bash shell
docker exec -it webserver bash

# Inside the container:
ls -la
cat /etc/os-release
nginx -v
exit
```

### 4.2 Different Shell Options

```bash
# Alpine-based images use sh
docker run -d --name alpine-test alpine sleep 3600
docker exec -it alpine-test sh

# Exit and clean up
exit
docker rm -f alpine-test
```

---

## Part 5: Building Docker Images

### 5.1 Create a Simple Application

Create a project directory:
```bash
mkdir -p ~/docker-lab/app
cd ~/docker-lab/app
```

Create `index.html`:
```html
<!DOCTYPE html>
<html>
<head>
    <title>Docker Lab 1</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }
        .container {
            text-align: center;
            padding: 50px;
            background: rgba(255,255,255,0.1);
            border-radius: 10px;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🐳 Docker Lab 1</h1>
        <p>Successfully built and running in a container!</p>
        <p>Hostname: <span id="hostname"></span></p>
    </div>
    <script>
        document.getElementById('hostname').textContent = window.location.hostname;
    </script>
</body>
</html>
```

### 5.2 Create Dockerfile

Create `Dockerfile`:
```dockerfile
# Use nginx as base image
FROM nginx:alpine

# Add metadata
LABEL maintainer="your-email@example.com"
LABEL version="1.0"
LABEL description="Docker Lab 1 - Simple Web App"

# Copy our custom HTML
COPY index.html /usr/share/nginx/html/index.html

# Expose port 80
EXPOSE 80

# Default command (inherited from nginx image)
CMD ["nginx", "-g", "daemon off;"]
```

### 5.3 Build the Image

```bash
# Build with a tag
docker build -t mywebapp:1.0 .

# Build with multiple tags
docker build -t mywebapp:1.0 -t mywebapp:latest .

# List images to verify
docker images | grep mywebapp
```

### 5.4 Run the Custom Image

```bash
# Run the custom image
docker run -d --name myapp -p 9090:80 mywebapp:1.0

# Test it
curl http://localhost:9090

# Or open in browser: http://localhost:9090
```

---

## Part 6: Pushing to Docker Hub

### 6.1 Login to Docker Hub

```bash
# Login (enter username and password when prompted)
docker login
```

### 6.2 Tag Image for Docker Hub

```bash
# Tag format: username/repository:tag
docker tag mywebapp:1.0 YOUR_USERNAME/mywebapp:1.0
docker tag mywebapp:1.0 YOUR_USERNAME/mywebapp:latest

# Verify tags
docker images | grep YOUR_USERNAME
```

### 6.3 Push to Docker Hub

```bash
# Push the image
docker push YOUR_USERNAME/mywebapp:1.0
docker push YOUR_USERNAME/mywebapp:latest

# Verify on Docker Hub website
```

### 6.4 Pull and Run from Docker Hub

```bash
# Remove local image
docker rmi YOUR_USERNAME/mywebapp:1.0

# Pull from Docker Hub
docker pull YOUR_USERNAME/mywebapp:1.0

# Run it
docker run -d -p 9091:80 YOUR_USERNAME/mywebapp:1.0
```

---

## Part 7: Clean Up

```bash
# Stop all running containers
docker stop $(docker ps -q)

# Remove all containers
docker rm $(docker ps -aq)

# Remove unused images
docker image prune -a

# Remove everything unused (containers, images, networks, volumes)
docker system prune -a
```

---

## 📝 Lab Exercises

### Exercise 1: Create and Run
1. Pull the `python:3.9-alpine` image
2. Run a container that prints "Hello from Python!"
3. View the output

### Exercise 2: Custom Image
1. Create a Dockerfile that:
   - Uses `python:3.9-alpine` as base
   - Copies a Python script
   - Runs the script on container start
2. Build and run the image

### Exercise 3: Docker Hub
1. Create a Docker Hub account (if not done)
2. Build a custom image
3. Push it to Docker Hub
4. Share the image name with a colleague
5. Have them pull and run your image

---

## 🔍 Troubleshooting

### Common Issues:

**"permission denied"**
```bash
# Add user to docker group (Linux)
sudo usermod -aG docker $USER
# Log out and log back in
```

**"port already in use"**
```bash
# Find what's using the port
lsof -i :8080
# Use a different port or stop the conflicting service
```

**"image not found"**
```bash
# Check image name spelling
docker images
# Pull the image first
docker pull image-name
```

---

## ✅ Checklist

- [ ] Verified Docker installation
- [ ] Pulled images from Docker Hub
- [ ] Listed and managed images
- [ ] Ran containers in foreground and background
- [ ] Used port mapping
- [ ] Viewed container logs
- [ ] Accessed container shell
- [ ] Built a custom Docker image
- [ ] Pushed image to Docker Hub
- [ ] Cleaned up resources

---

## 📚 Key Commands Summary

| Command | Description |
|---------|-------------|
| `docker images` | List images |
| `docker pull` | Download image |
| `docker run` | Run container |
| `docker ps` | List containers |
| `docker logs` | View logs |
| `docker exec -it` | Access shell |
| `docker build -t` | Build image |
| `docker push` | Push to registry |
| `docker stop` | Stop container |
| `docker rm` | Remove container |
| `docker rmi` | Remove image |
