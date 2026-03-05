# Docker Setup Guide

## Prerequisites
1. Docker Desktop must be running (check system tray icon)

## Commands to Run (in order)

### 1. Verify Docker is working
```bash
docker --version
docker ps
```

### 2. Start all services
```bash
docker-compose up -d
```

### 3. Check if containers are running
```bash
docker ps
```
You should see 3 containers:
- devtinder-mongodb
- devtinder-backend
- devtinder-frontend

### 4. View logs
```bash
docker-compose logs -f
```
Press Ctrl+C to exit logs

### 5. Access your application
- Frontend: http://localhost:5173
- Backend: http://localhost:3000
- MongoDB: localhost:27017

### 6. Stop all services
```bash
docker-compose down
```

## Verification Checklist

✅ Docker Desktop is running
✅ Run: `docker ps` - shows 3 running containers
✅ Frontend opens at http://localhost:5173
✅ Backend responds at http://localhost:3000
✅ No local MongoDB or Node.js needed

## Troubleshooting

If containers fail to start:
```bash
docker-compose down
docker-compose up --build
```

If you see port conflicts:
```bash
# Stop local MongoDB/Node if running
docker-compose down
docker-compose up -d
```
