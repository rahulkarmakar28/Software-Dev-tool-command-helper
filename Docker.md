# 🐳 Docker Complete Guide (Beginner → Advanced)

This guide covers everything from **basics → images → containers → networking → volumes → docker-compose → production tips**

---

# Prerequisites

* Linux / Mac / Windows (WSL recommended)
* Install Docker

Check installation:

```bash
docker --version
docker info
```

---

# What is Docker?

Docker is a platform to:
 **Build, ship, and run applications inside containers**

---

# 1. Images vs Containers

| Concept   | Meaning                        |
| --------- | ------------------------------ |
| Image     | Blueprint (like class)         |
| Container | Running instance (like object) |

---

# 2. Basic Docker Commands

## Run container

```bash
docker run nginx
```

## Run in background

```bash
docker run -d nginx
```

## List containers

```bash
docker ps
docker ps -a
```

## Stop container

```bash
docker stop <container-id>
```

## Remove container

```bash
docker rm <container-id>
```

---

# 3. Port Mapping

```bash
docker run -d -p 8080:80 nginx
```

Access:

```
http://localhost:8080
```

---

# 4. Images

## Pull image

```bash
docker pull nginx
```

## List images

```bash
docker images
```

## Remove image

```bash
docker rmi nginx
```

---

# 5. Build Your Own Image

## Create Dockerfile

```Dockerfile
FROM node:18

WORKDIR /app

COPY package.json .
RUN npm install

COPY . .

CMD ["node", "index.js"]
```

## Build image

```bash
docker build -t my-app .
```

## Run

```bash
docker run -p 3000:3000 my-app
```

---

# 6. Volumes (Data Persistence)

```bash
docker volume create my-volume
```

## Use volume

```bash
docker run -d -v my-volume:/data nginx
```

---

# 🔗 7. Bind Mounts

```bash
docker run -v $(pwd):/app node
```

 Sync local files with container

---

# 8. Networking

## Create network

```bash
docker network create my-network
```

## Run containers in same network

```bash
docker run -d --name app --network my-network nginx
docker run -d --name db --network my-network mongo
```

 Containers can talk using names (`db`, `app`)

---

# 9. Logs & Debugging

```bash
docker logs <container-id>
docker exec -it <container-id> /bin/bash
```

---

# 10. Restart Policies

```bash
docker run -d --restart always nginx
```

---

# 11. Docker Compose (Multi-container)

## Create `docker-compose.yml`

```yaml
version: "3"
services:
  app:
    build: .
    ports:
      - "3000:3000"
  db:
    image: mongo
    ports:
      - "27017:27017"
```

## Start

```bash
docker-compose up -d
```

## Stop

```bash
docker-compose down
```

---

# 12. Multi-stage Builds (Optimization)

```Dockerfile
FROM node:18 AS builder
WORKDIR /app
COPY . .
RUN npm install && npm run build

FROM node:18-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/index.js"]
```

---

# 13. Environment Variables

```bash
docker run -e NODE_ENV=production my-app
```

---

# 14. Push to Docker Hub

## Login

```bash
docker login
```

## Tag image

```bash
docker tag my-app username/my-app
```

## Push

```bash
docker push username/my-app
```

---

# 15. Cleanup

```bash
docker system prune
docker container prune
docker image prune
```

---

# 16. Advanced Commands

## Inspect container

```bash
docker inspect <container-id>
```

## Stats (CPU, memory)

```bash
docker stats
```

## Copy files

```bash
docker cp file.txt <container-id>:/app
```

---

# 17. Production Best Practices

* Use **alpine images** (small size)
* Use **multi-stage builds**
* Avoid running as root
* Use `.dockerignore`
* Keep containers stateless

---

# Example .dockerignore

```
node_modules
.git
.env
```

---

# Key Concepts Summary

| Concept   | Meaning               |
| --------- | --------------------- |
| Container | Running app           |
| Image     | Blueprint             |
| Volume    | Persistent storage    |
| Network   | Communication         |
| Compose   | Multi-container setup |

---

# Real-world Architecture (Your Case)

For your microservices:

| Service            | Port |
| ------------------ | ---- |
| API Gateway        | 3000 |
| Auth Service       | 3001 |
| Payment Service    | 3002 |
| Evaluation Service | 3003 |

 Each service = separate container
 Use Docker Compose for orchestration

---

# One-line Summary

Docker = **Run your app anywhere consistently**

---
