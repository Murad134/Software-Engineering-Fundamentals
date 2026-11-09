# Docker Important Commands — Beginner to Intermediate

A practical collection of essential Docker commands for managing containers, images, volumes, networks, build cache, and Docker resources.

## 1. Docker Basic Commands

### Check Docker Version

```bash
docker --version
docker compose version
```

### Check Docker Information

```bash
docker info
```

### Check Docker System Status

```bash
docker system df
```

---

## 2. Container Management

A Container is a running or stopped instance of a Docker Image.

### List Running Containers

```bash
docker ps
```

### List All Containers

```bash
docker ps -a
```

### Create and Run a Container

```bash
docker run -d --name my-container nginx
```

### Stop a Container

```bash
docker stop container_name
```

### Start a Stopped Container

```bash
docker start container_name
```

### Restart a Container

```bash
docker restart container_name
```

### Remove a Container

```bash
docker rm container_name
```

### Force Remove a Container

```bash
docker rm -f container_name
```

### Remove All Containers

```powershell
docker ps -aq | ForEach-Object { docker rm -f $_ }
```

### View Container Logs

```bash
docker logs container_name
```

### Follow Live Logs

```bash
docker logs -f container_name
```

### Access Container Terminal

```bash
docker exec -it container_name sh
```

For Ubuntu-based containers:

```bash
docker exec -it container_name bash
```

---

## 3. Docker Image Management

An Image is a blueprint used to create Docker Containers.

### List All Images

```bash
docker images
```

### Download an Image

```bash
docker pull nginx
```

### Build an Image

```bash
docker build -t my-app .
```

### Remove an Image

```bash
docker rmi image_name
```

### Force Remove an Image

```bash
docker rmi -f image_name
```

### Remove All Images

```powershell
docker images -aq | Sort-Object -Unique | ForEach-Object { docker rmi -f $_ }
```

### Inspect an Image

```bash
docker inspect image_name
```

---

## 4. Docker Volume Management

Volumes are used to persist data outside the lifecycle of containers.

For example, PostgreSQL database data can be stored in Docker Volumes.

### List All Volumes

```bash
docker volume ls
```

### Create a Volume

```bash
docker volume create my-volume
```

### Inspect a Volume

```bash
docker volume inspect my-volume
```

### Remove a Volume

```bash
docker volume rm my-volume
```

### Remove All Unused Volumes

```bash
docker volume prune -f
```

### Remove All Volumes (including volumes used by removed containers)

```bash
docker volume ls -q | ForEach-Object { docker volume rm -f $_ }
```

**Important:** Deleting a database volume permanently deletes the data stored inside it.

---

## 5. Docker Network Management

Docker Networks allow containers to communicate with each other.

For example:

- Frontend communicates with Backend.
- Backend communicates with PostgreSQL.
- Containers communicate using service names.

### List Networks

```bash
docker network ls
```

### Create a Network

```bash
docker network create my-network
```

### Inspect a Network

```bash
docker network inspect my-network
```

### Remove a Network

```bash
docker network rm my-network
```

### Remove All Unused Networks

```bash
docker network prune -f
```

---

## 6. Docker Build Cache Management

Docker uses build cache to speed up image building.

### Check Build Cache Usage

```bash
docker builder du
```

### Remove Unused Build Cache

```bash
docker builder prune -f
```

### Remove All Build Cache

```bash
docker builder prune -a -f
```

---

## 7. Docker Cleanup Commands

### Remove Stopped Containers

```bash
docker container prune -f
```

### Remove Unused Images

```bash
docker image prune -a -f
```

### Remove Unused Volumes

```bash
docker volume prune -f
```

### Remove Unused Networks

```bash
docker network prune -f
```

### Complete Docker Cleanup

```bash
docker system prune -a --volumes -f
```

This removes:

- All stopped containers.
- All unused images.
- All unused networks.
- All unused volumes.
- Build cache.

**Warning:** This command can permanently delete database data stored in unused Docker volumes.

---

## 8. Docker Compose Commands

Docker Compose manages multiple containers using a `docker-compose.yml` or `compose.yaml` file.

### Start All Services

```bash
docker compose up
```

### Start Services in Background

```bash
docker compose up -d
```

### Build and Start Services

```bash
docker compose up --build
```

### Stop Services

```bash
docker compose stop
```

### Stop and Remove Project Containers and Networks

```bash
docker compose down
```

### Remove Project Containers, Networks and Volumes

```bash
docker compose down -v
```

**Warning:** `-v` removes Compose-managed volumes and can delete database data.

### View Running Services

```bash
docker compose ps
```

### View All Service Logs

```bash
docker compose logs
```

### Follow Live Logs

```bash
docker compose logs -f
```

### View Specific Service Logs

```bash
docker compose logs -f backend
```

### Restart a Specific Service

```bash
docker compose restart backend
```

### Rebuild a Specific Service

```bash
docker compose up --build backend
```

### Execute a Command Inside a Service

```bash
docker compose exec backend sh
```

### List Compose Services

```bash
docker compose config --services
```

---

## 9. Verify Docker Cleanup

After cleaning Docker resources, use these commands to verify the result.

### Check Containers

```bash
docker ps -a
```

### Check Images

```bash
docker images
```

### Check Volumes

```bash
docker volume ls
```

### Check Networks

```bash
docker network ls
```

Default networks normally remain:

- bridge
- host
- none

### Check Build Cache

```bash
docker builder du
```

### Check Overall Docker Storage

```bash
docker system df
```

---

## 10. Real-World Example: School Admission System

Suppose your project contains three services:

```text
School Admission System/
│
├── frontend/
│   └── Dockerfile
│
├── backend/
│   └── Dockerfile
│
└── docker-compose.yml
```

Your Docker Compose manages:

```text
Docker Compose
     |
     |--- Frontend Container
     |
     |--- Backend Container
     |
     |--- PostgreSQL Container
     |
     |--- Admission Network
     |
     |--- PostgreSQL Volume
```

### Start the Project

```powershell
cd "D:\Dhaka___\School Admission System"

docker compose up --build
```

### Check Containers

```bash
docker compose ps
```

### Monitor Logs

```bash
docker compose logs -f
```

### Stop the Project

```bash
docker compose down
```

### Stop and Remove Database Volume Too

```bash
docker compose down -v
```

### Rebuild and Restart

```bash
docker compose up --build -d
```

---

## 11. Important Command Comparison

| Command | Purpose |
|---|---|
| `docker stop` | Stop a container |
| `docker rm` | Remove a container |
| `docker rmi` | Remove an image |
| `docker volume rm` | Remove a volume |
| `docker network rm` | Remove a network |
| `docker compose down` | Remove Compose containers and networks |
| `docker compose down -v` | Also remove Compose-managed volumes |
| `docker compose up --build` | Build and start services |
| `docker system df` | Check Docker storage |
| `docker system prune -a --volumes -f` | Clean unused Docker resources |

## 12. Important Things to Remember

1. Removing a Container does not automatically delete its Image.
2. Removing a Container does not automatically delete its named Volume.
3. Docker Volumes are important for database persistence.
4. Docker Networks enable communication between containers.
5. Docker Compose simplifies multi-container application management.
6. `docker compose down` does not normally delete named volumes.
7. `docker compose down -v` can delete database data.
8. `docker system prune -a --volumes -f` cleans unused resources across projects, not just the current project.
9. Docker cleanup does not delete your local source-code files.
10. Always inspect resources before running destructive cleanup commands.

---

**Learning Goal:** Understand Docker resource management, container lifecycle, image management, persistent storage, networking, Docker Compose, and cleanup operations.