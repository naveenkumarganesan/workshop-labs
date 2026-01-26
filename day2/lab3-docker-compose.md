# Lab 3: Docker Compose
## Node.js Backend, React Frontend, and MongoDB

---

## 🎯 Objectives

By the end of this lab, you will be able to:
- Create Docker Compose files for multi-container applications
- Configure services, networks, and volumes
- Use environment variables and .env files
- Manage multi-container applications easily

---

## Prerequisites

- Docker and Docker Compose installed
- Completed Lab 2 (or use provided files)

---

## Project Structure

```
fullstack-app/
├── frontend/
│   ├── src/
│   ├── Dockerfile
│   └── nginx.conf
├── backend/
│   ├── src/
│   └── Dockerfile
├── docker-compose.yml
├── docker-compose.dev.yml
├── docker-compose.prod.yml
└── .env
```

---

## Part 1: Basic Docker Compose

### 1.1 Create docker-compose.yml

```yaml
version: "3.9"

services:
  # MongoDB Database
  mongodb:
    image: mongo:6
    container_name: fullstack-mongodb
    restart: unless-stopped
    ports:
      - "27017:27017"
    volumes:
      - mongodb-data:/data/db
    environment:
      - MONGO_INITDB_DATABASE=fullstack
    networks:
      - fullstack-network

  # Node.js Backend API
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: fullstack-backend
    restart: unless-stopped
    ports:
      - "4000:4000"
    environment:
      - NODE_ENV=development
      - PORT=4000
      - MONGODB_URI=mongodb://mongodb:27017/fullstack
    depends_on:
      - mongodb
    networks:
      - fullstack-network

  # React Frontend
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
      args:
        - REACT_APP_API_URL=http://localhost:4000
    container_name: fullstack-frontend
    restart: unless-stopped
    ports:
      - "3000:3000"
    depends_on:
      - backend
    networks:
      - fullstack-network

networks:
  fullstack-network:
    driver: bridge

volumes:
  mongodb-data:
```

### 1.2 Start All Services

```bash
cd ~/fullstack-app

# Build and start all services
docker compose up --build

# Or in detached mode
docker compose up -d --build

# View logs
docker compose logs -f

# View specific service logs
docker compose logs -f backend
```

### 1.3 Verify Services

```bash
# List running services
docker compose ps

# Check health
curl http://localhost:4000/health
curl http://localhost:3000
```

---

## Part 2: Using Environment Variables

### 2.1 Create .env File

```env
# .env
# Application
NODE_ENV=development
APP_NAME=fullstack-app

# Backend
BACKEND_PORT=4000
API_URL=http://localhost:4000

# MongoDB
MONGO_DATABASE=fullstack
MONGO_PORT=27017

# Frontend
FRONTEND_PORT=3000
```

### 2.2 Update docker-compose.yml to Use .env

```yaml
version: "3.9"

services:
  mongodb:
    image: mongo:6
    container_name: ${APP_NAME}-mongodb
    restart: unless-stopped
    ports:
      - "${MONGO_PORT}:27017"
    volumes:
      - mongodb-data:/data/db
    environment:
      - MONGO_INITDB_DATABASE=${MONGO_DATABASE}
    networks:
      - app-network

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: ${APP_NAME}-backend
    restart: unless-stopped
    ports:
      - "${BACKEND_PORT}:4000"
    environment:
      - NODE_ENV=${NODE_ENV}
      - PORT=4000
      - MONGODB_URI=mongodb://mongodb:27017/${MONGO_DATABASE}
    depends_on:
      - mongodb
    networks:
      - app-network

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
      args:
        - REACT_APP_API_URL=${API_URL}
    container_name: ${APP_NAME}-frontend
    restart: unless-stopped
    ports:
      - "${FRONTEND_PORT}:3000"
    depends_on:
      - backend
    networks:
      - app-network

networks:
  app-network:
    driver: bridge

volumes:
  mongodb-data:
```

---

## Part 3: Development Configuration

### 3.1 Create docker-compose.dev.yml

```yaml
# docker-compose.dev.yml
version: "3.9"

services:
  mongodb:
    image: mongo:6
    container_name: dev-mongodb
    ports:
      - "27017:27017"
    volumes:
      - dev-mongodb-data:/data/db
    networks:
      - dev-network

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile.dev
    container_name: dev-backend
    ports:
      - "4000:4000"
    environment:
      - NODE_ENV=development
      - MONGODB_URI=mongodb://mongodb:27017/fullstack-dev
    volumes:
      - ./backend/src:/app/src  # Hot reload
      - /app/node_modules
    depends_on:
      - mongodb
    networks:
      - dev-network

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile.dev
    container_name: dev-frontend
    ports:
      - "3000:3000"
    environment:
      - REACT_APP_API_URL=http://localhost:4000
      - CHOKIDAR_USEPOLLING=true  # Hot reload on Windows/Mac
    volumes:
      - ./frontend/src:/app/src  # Hot reload
      - /app/node_modules
    depends_on:
      - backend
    networks:
      - dev-network

networks:
  dev-network:
    driver: bridge

volumes:
  dev-mongodb-data:
```

### 3.2 Create backend/Dockerfile.dev

```dockerfile
# backend/Dockerfile.dev
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 4000

# Use nodemon for hot reload
CMD ["npm", "run", "dev"]
```

### 3.3 Create frontend/Dockerfile.dev

```dockerfile
# frontend/Dockerfile.dev
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

# React dev server
CMD ["npm", "start"]
```

### 3.4 Run Development Mode

```bash
# Start development environment
docker compose -f docker-compose.dev.yml up --build

# Changes to source code will auto-reload!
```

---

## Part 4: Production Configuration

### 4.1 Create docker-compose.prod.yml

```yaml
# docker-compose.prod.yml
version: "3.9"

services:
  mongodb:
    image: mongo:6
    container_name: prod-mongodb
    restart: always
    volumes:
      - prod-mongodb-data:/data/db
    environment:
      - MONGO_INITDB_ROOT_USERNAME=${MONGO_USER}
      - MONGO_INITDB_ROOT_PASSWORD=${MONGO_PASSWORD}
      - MONGO_INITDB_DATABASE=fullstack
    networks:
      - prod-network
    # No exposed ports in production!

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: prod-backend
    restart: always
    environment:
      - NODE_ENV=production
      - MONGODB_URI=mongodb://${MONGO_USER}:${MONGO_PASSWORD}@mongodb:27017/fullstack?authSource=admin
    depends_on:
      - mongodb
    networks:
      - prod-network
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
      args:
        - REACT_APP_API_URL=${PRODUCTION_API_URL}
    container_name: prod-frontend
    restart: always
    ports:
      - "80:3000"
    depends_on:
      - backend
    networks:
      - prod-network
    deploy:
      resources:
        limits:
          cpus: '0.25'
          memory: 256M

  # Reverse Proxy (Optional)
  nginx:
    image: nginx:alpine
    container_name: prod-nginx
    restart: always
    ports:
      - "443:443"
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/ssl:/etc/nginx/ssl:ro
    depends_on:
      - frontend
      - backend
    networks:
      - prod-network

networks:
  prod-network:
    driver: bridge

volumes:
  prod-mongodb-data:
```

### 4.2 Create .env.prod

```env
# .env.prod
NODE_ENV=production
MONGO_USER=admin
MONGO_PASSWORD=supersecretpassword
PRODUCTION_API_URL=https://api.myapp.com
```

### 4.3 Run Production Mode

```bash
# Start production environment
docker compose -f docker-compose.prod.yml --env-file .env.prod up -d --build
```

---

## Part 5: Docker Compose Commands

### 5.1 Essential Commands

```bash
# Start services
docker compose up

# Start in background
docker compose up -d

# Build and start
docker compose up --build

# Start specific service
docker compose up backend

# Stop services
docker compose stop

# Stop and remove containers
docker compose down

# Remove volumes too
docker compose down -v

# Remove everything including images
docker compose down --rmi all -v
```

### 5.2 Service Management

```bash
# View running services
docker compose ps

# View logs
docker compose logs

# Follow logs
docker compose logs -f

# Logs for specific service
docker compose logs -f backend

# Execute command in service
docker compose exec backend sh

# Run one-off command
docker compose run backend npm test

# Restart services
docker compose restart

# Restart specific service
docker compose restart backend
```

### 5.3 Scaling Services

```bash
# Scale a service
docker compose up -d --scale backend=3

# Note: Need to use different port binding or load balancer
```

---

## Part 6: Adding Redis Cache

### 6.1 Update docker-compose.yml

```yaml
version: "3.9"

services:
  mongodb:
    image: mongo:6
    container_name: fullstack-mongodb
    restart: unless-stopped
    ports:
      - "27017:27017"
    volumes:
      - mongodb-data:/data/db
    networks:
      - fullstack-network

  redis:
    image: redis:alpine
    container_name: fullstack-redis
    restart: unless-stopped
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    networks:
      - fullstack-network
    command: redis-server --appendonly yes

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: fullstack-backend
    restart: unless-stopped
    ports:
      - "4000:4000"
    environment:
      - NODE_ENV=development
      - PORT=4000
      - MONGODB_URI=mongodb://mongodb:27017/fullstack
      - REDIS_URL=redis://redis:6379
    depends_on:
      - mongodb
      - redis
    networks:
      - fullstack-network

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
      args:
        - REACT_APP_API_URL=http://localhost:4000
    container_name: fullstack-frontend
    restart: unless-stopped
    ports:
      - "3000:3000"
    depends_on:
      - backend
    networks:
      - fullstack-network

networks:
  fullstack-network:
    driver: bridge

volumes:
  mongodb-data:
  redis-data:
```

### 6.2 Update Backend to Use Redis

Add to backend package.json:
```json
{
  "dependencies": {
    "redis": "^4.6.0"
  }
}
```

Update backend/src/index.js:
```javascript
const { createClient } = require('redis');

// Redis connection
const redisClient = createClient({
  url: process.env.REDIS_URL || 'redis://localhost:6379'
});

redisClient.on('error', (err) => console.log('Redis Client Error', err));
redisClient.connect().then(() => console.log('✅ Connected to Redis'));

// Example: Cache tasks
app.get('/api/tasks', async (req, res) => {
  try {
    // Check cache first
    const cached = await redisClient.get('tasks');
    if (cached) {
      return res.json(JSON.parse(cached));
    }

    // Fetch from database
    const tasks = await Task.find().sort({ createdAt: -1 });
    
    // Cache for 60 seconds
    await redisClient.setEx('tasks', 60, JSON.stringify(tasks));
    
    res.json(tasks);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// Invalidate cache on changes
const invalidateCache = async () => {
  await redisClient.del('tasks');
};
```

---

## Part 7: Health Checks

### 7.1 Add Health Checks to docker-compose.yml

```yaml
services:
  mongodb:
    image: mongo:6
    healthcheck:
      test: echo 'db.runCommand("ping").ok' | mongosh localhost:27017/test --quiet
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  redis:
    image: redis:alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 30s
      timeout: 10s
      retries: 3

  backend:
    build: ./backend
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:4000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 10s
    depends_on:
      mongodb:
        condition: service_healthy
      redis:
        condition: service_healthy
```

---

## 📝 Lab Exercises

### Exercise 1: Add Adminer
Add a web-based database admin tool:
```yaml
adminer:
  image: adminer
  ports:
    - "8080:8080"
  depends_on:
    - mongodb
```

### Exercise 2: Multiple Environments
1. Create separate compose files for dev, staging, and prod
2. Use different .env files for each
3. Test switching between environments

### Exercise 3: Add Monitoring
Add Prometheus and Grafana for monitoring (preview of Lab 5)

---

## ✅ Checklist

- [ ] Created basic docker-compose.yml
- [ ] Started all services with one command
- [ ] Used environment variables and .env files
- [ ] Created development configuration with hot reload
- [ ] Created production configuration
- [ ] Added Redis cache service
- [ ] Implemented health checks
- [ ] Practiced Docker Compose commands

---

## 🔍 Troubleshooting

**Service can't connect to another service:**
- Use service name as hostname (e.g., `mongodb` not `localhost`)
- Ensure services are on the same network
- Check depends_on is configured

**Volume permission issues:**
```bash
# Check volume permissions
docker compose exec backend ls -la /app
```

**Service keeps restarting:**
```bash
# Check logs
docker compose logs service-name

# Check health status
docker compose ps
```

**Port conflicts:**
```bash
# Check what's using the port
lsof -i :3000
# Change port in docker-compose.yml
```
