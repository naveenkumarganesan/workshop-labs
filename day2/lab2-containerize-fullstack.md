# Lab 2: Containerize Full-Stack Application
## Frontend (React) and Backend (Node.js + MongoDB)

---

## 🎯 Objectives

By the end of this lab, you will be able to:
- Containerize a React frontend application
- Containerize a Node.js backend API
- Connect to MongoDB in containers
- Use multi-stage builds for optimization

---

## Prerequisites

- Docker installed
- Basic knowledge of Node.js and React
- Text editor (VS Code recommended)

---

## Project Structure

```
fullstack-app/
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── Dockerfile
├── backend/
│   ├── src/
│   ├── package.json
│   └── Dockerfile
└── docker-compose.yml
```

---

## Part 1: Create the Backend (Node.js + Express)

### 1.1 Setup Backend Directory

```bash
mkdir -p fullstack-app/backend
cd fullstack-app/backend
```

### 1.2 Create package.json

```json
{
  "name": "backend",
  "version": "1.0.0",
  "description": "Node.js backend with MongoDB",
  "main": "src/index.js",
  "scripts": {
    "start": "node src/index.js",
    "dev": "nodemon src/index.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "mongoose": "^7.5.0",
    "cors": "^2.8.5",
    "dotenv": "^16.3.1"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}
```

### 1.3 Create src/index.js

```javascript
const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');
require('dotenv').config();

const app = express();
const PORT = process.env.PORT || 4000;
const MONGODB_URI = process.env.MONGODB_URI || 'mongodb://localhost:27017/fullstack';

// Middleware
app.use(cors());
app.use(express.json());

// MongoDB Connection
mongoose.connect(MONGODB_URI)
  .then(() => console.log('✅ Connected to MongoDB'))
  .catch(err => console.error('❌ MongoDB connection error:', err));

// Task Schema
const taskSchema = new mongoose.Schema({
  title: { type: String, required: true },
  completed: { type: Boolean, default: false },
  createdAt: { type: Date, default: Date.now }
});

const Task = mongoose.model('Task', taskSchema);

// Routes
app.get('/health', (req, res) => {
  res.json({ status: 'healthy', timestamp: new Date() });
});

app.get('/api/tasks', async (req, res) => {
  try {
    const tasks = await Task.find().sort({ createdAt: -1 });
    res.json(tasks);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.post('/api/tasks', async (req, res) => {
  try {
    const task = new Task({ title: req.body.title });
    await task.save();
    res.status(201).json(task);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

app.put('/api/tasks/:id', async (req, res) => {
  try {
    const task = await Task.findByIdAndUpdate(
      req.params.id,
      { completed: req.body.completed },
      { new: true }
    );
    res.json(task);
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

app.delete('/api/tasks/:id', async (req, res) => {
  try {
    await Task.findByIdAndDelete(req.params.id);
    res.status(204).send();
  } catch (error) {
    res.status(400).json({ error: error.message });
  }
});

// Start server
app.listen(PORT, '0.0.0.0', () => {
  console.log(`🚀 Server running on port ${PORT}`);
});
```

### 1.4 Create Backend Dockerfile

```dockerfile
# backend/Dockerfile
FROM node:18-alpine

# Create app directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy source code
COPY src/ ./src/

# Expose port
EXPOSE 4000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:4000/health || exit 1

# Start application
CMD ["npm", "start"]
```

### 1.5 Create .dockerignore for Backend

```
node_modules
npm-debug.log
.env
.git
.gitignore
README.md
```

### 1.6 npm install

```bash
docker run --rm -it -v .\backend:/app -w /app node:18-alpine sh -c "npm install"
```

---

## Part 2: Create the Frontend (React)

### 2.1 Setup Frontend Directory

```bash
cd ~/fullstack-app
npx create-react-app frontend --template typescript
# Or without TypeScript:
# npx create-react-app frontend

# Or
# Create a React app using node:18-alpine
docker run --rm -it -v .\frontend:/app -w /app node:18-alpine sh -c "npm install -g create-react-app && create-react-app ."

cd frontend
```

### 2.2 Create src/App.js (or App.tsx)

Replace the contents with:

```jsx
import React, { useState, useEffect } from 'react';
import './App.css';

const API_URL = process.env.REACT_APP_API_URL || 'http://localhost:4000';

function App() {
  const [tasks, setTasks] = useState([]);
  const [newTask, setNewTask] = useState('');
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetchTasks();
  }, []);

  const fetchTasks = async () => {
    try {
      const response = await fetch(`${API_URL}/api/tasks`);
      const data = await response.json();
      setTasks(data);
    } catch (error) {
      console.error('Error fetching tasks:', error);
    } finally {
      setLoading(false);
    }
  };

  const addTask = async (e) => {
    e.preventDefault();
    if (!newTask.trim()) return;

    try {
      const response = await fetch(`${API_URL}/api/tasks`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ title: newTask }),
      });
      const task = await response.json();
      setTasks([task, ...tasks]);
      setNewTask('');
    } catch (error) {
      console.error('Error adding task:', error);
    }
  };

  const toggleTask = async (id, completed) => {
    try {
      const response = await fetch(`${API_URL}/api/tasks/${id}`, {
        method: 'PUT',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ completed: !completed }),
      });
      const updatedTask = await response.json();
      setTasks(tasks.map(t => t._id === id ? updatedTask : t));
    } catch (error) {
      console.error('Error updating task:', error);
    }
  };

  const deleteTask = async (id) => {
    try {
      await fetch(`${API_URL}/api/tasks/${id}`, { method: 'DELETE' });
      setTasks(tasks.filter(t => t._id !== id));
    } catch (error) {
      console.error('Error deleting task:', error);
    }
  };

  if (loading) {
    return <div className="App"><h2>Loading...</h2></div>;
  }

  return (
    <div className="App">
      <header className="App-header">
        <h1>📝 Task Manager</h1>
        <p>Docker + React + Node.js + MongoDB</p>
      </header>

      <main className="App-main">
        <form onSubmit={addTask} className="task-form">
          <input
            type="text"
            value={newTask}
            onChange={(e) => setNewTask(e.target.value)}
            placeholder="Add a new task..."
            className="task-input"
          />
          <button type="submit" className="add-btn">Add Task</button>
        </form>

        <ul className="task-list">
          {tasks.map(task => (
            <li key={task._id} className={`task-item ${task.completed ? 'completed' : ''}`}>
              <input
                type="checkbox"
                checked={task.completed}
                onChange={() => toggleTask(task._id, task.completed)}
              />
              <span className="task-title">{task.title}</span>
              <button 
                onClick={() => deleteTask(task._id)}
                className="delete-btn"
              >
                🗑️
              </button>
            </li>
          ))}
        </ul>

        {tasks.length === 0 && (
          <p className="no-tasks">No tasks yet. Add one above!</p>
        )}
      </main>
    </div>
  );
}

export default App;
```

### 2.3 Create src/App.css

```css
.App {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

.App-header {
  padding: 40px 20px;
  text-align: center;
  color: white;
}

.App-header h1 {
  margin: 0;
  font-size: 2.5rem;
}

.App-header p {
  margin: 10px 0 0;
  opacity: 0.8;
}

.App-main {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
}

.task-form {
  display: flex;
  gap: 10px;
  margin-bottom: 30px;
}

.task-input {
  flex: 1;
  padding: 15px;
  font-size: 1rem;
  border: none;
  border-radius: 8px;
  outline: none;
}

.add-btn {
  padding: 15px 25px;
  font-size: 1rem;
  background: #4CAF50;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background 0.3s;
}

.add-btn:hover {
  background: #45a049;
}

.task-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.task-item {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 15px 20px;
  background: white;
  border-radius: 8px;
  margin-bottom: 10px;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

.task-item.completed .task-title {
  text-decoration: line-through;
  opacity: 0.6;
}

.task-title {
  flex: 1;
  font-size: 1.1rem;
}

.delete-btn {
  background: none;
  border: none;
  font-size: 1.2rem;
  cursor: pointer;
  opacity: 0.6;
  transition: opacity 0.3s;
}

.delete-btn:hover {
  opacity: 1;
}

.no-tasks {
  text-align: center;
  color: white;
  opacity: 0.8;
  font-size: 1.1rem;
}

input[type="checkbox"] {
  width: 20px;
  height: 20px;
  cursor: pointer;
}
```

### 2.4 Create Frontend Dockerfile (Multi-stage Build)

```dockerfile
# frontend/Dockerfile

# Build stage
FROM node:18-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy source code
COPY . .

# Build argument for API URL
ARG REACT_APP_API_URL
ENV REACT_APP_API_URL=$REACT_APP_API_URL

# Build the app
RUN npm run build

# Production stage
FROM nginx:alpine

# Copy custom nginx config
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copy built assets from builder
COPY --from=builder /app/build /usr/share/nginx/html

# Expose port
EXPOSE 3000

# Start nginx
CMD ["nginx", "-g", "daemon off;"]
```

### 2.5 Create frontend/nginx.conf

```nginx
server {
    listen 3000;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    # Gzip compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml;

    # Handle React Router
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

### 2.6 Create .dockerignore for Frontend

```
node_modules
build
.git
.gitignore
README.md
Dockerfile
.dockerignore
```

---

## Part 3: Build and Test Individually

### 3.1 Build Backend Image

```bash
cd ~/fullstack-app/backend

# Build the image
docker build -t fullstack-backend:1.0 .

# Verify
docker images | grep fullstack-backend
```

### 3.2 Build Frontend Image

```bash
cd ~/fullstack-app/frontend

# Build with API URL argument
docker build \
  --build-arg REACT_APP_API_URL=http://localhost:4000 \
  -t fullstack-frontend:1.0 .

# Verify
docker images | grep fullstack-frontend
```

### 3.3 Run MongoDB

```bash
docker run -d \
  --name mongodb \
  -p 27017:27017 \
  -v mongodb-data:/data/db \
  mongo:6
```

### 3.4 Run Backend

```bash
docker run -d \
  --name backend \
  -p 4000:4000 \
  -e MONGODB_URI=mongodb://host.docker.internal:27017/fullstack \
  fullstack-backend:1.0

# Check logs
docker logs backend
```

### 3.5 Run Frontend

```bash
docker run -d \
  --name frontend \
  -p 3000:3000 \
  fullstack-frontend:1.0
```

### 3.6 Test the Application

1. Open http://localhost:3000 in your browser
2. Add some tasks
3. Mark tasks as complete
4. Delete tasks
5. Refresh the page to verify persistence

---

## Part 4: Clean Up

```bash
# Stop and remove containers
docker stop frontend backend mongodb
docker rm frontend backend mongodb

# Remove volume (optional - deletes data)
docker volume rm mongodb-data

# Remove images (optional)
docker rmi fullstack-frontend:1.0 fullstack-backend:1.0
```

---

## 📝 Lab Exercises

### Exercise 1: Add a Feature
1. Add a "Clear Completed" button to the frontend
2. Create the corresponding API endpoint
3. Rebuild and test

### Exercise 2: Environment Variables
1. Add environment variable support for different API URLs
2. Build separate images for dev and production

### Exercise 3: Image Optimization
1. Check the size of your images
2. Try to reduce the image size using:
   - Smaller base images
   - Multi-stage builds
   - .dockerignore optimization

---

## ✅ Checklist

- [ ] Created Node.js backend with Express
- [ ] Connected backend to MongoDB
- [ ] Created React frontend
- [ ] Created Dockerfiles for both services
- [ ] Used multi-stage build for frontend
- [ ] Built Docker images
- [ ] Ran all services in containers
- [ ] Tested the full application
- [ ] Cleaned up resources

---

## 🔍 Troubleshooting

**Backend can't connect to MongoDB:**
```bash
# Check if MongoDB is running
docker ps | grep mongo

# Check backend logs
docker logs backend

# Use host.docker.internal on Mac/Windows for localhost
```

**Frontend shows network error:**
```bash
# Check if backend is running
curl http://localhost:4000/health

# Check browser console for CORS errors
# Verify REACT_APP_API_URL is correct
```

**Build fails:**
```bash
# Check Dockerfile syntax
# Ensure all files exist
# Try building with --no-cache
docker build --no-cache -t image-name .
```
