# Complete Docker Cleanup Guide (Windows PowerShell)

This guide explains how to completely clean Docker resources on Windows using PowerShell.

It removes all running and stopped containers, unused images, volumes, networks, and build cache.

## 1. Open PowerShell

1. Press `Win + X`.
2. Select **Terminal** or **Windows PowerShell**.
3. Make sure Docker Desktop is running.

Alternatively:

- Press `Win + R`.
- Type `powershell`.
- Press Enter.

Your terminal prompt should look like:

```powershell
PS C:\Users\USER>
```

## 2. Check Docker Status

```powershell
docker info
```

If Docker is running successfully, Docker client and server information will appear.

## 3. Remove All Containers

The following command removes both running and stopped containers:

```powershell
docker rm -f (docker ps -aq)
```

- `docker ps -a` — Lists all containers.
- `-q` — Returns only container IDs.
- `docker rm -f` — Forcefully removes containers, including running ones.

## 4. Remove All Unused Docker Resources

```powershell
docker system prune -a --volumes -f
```

This removes:

- Unused images.
- Unused networks.
- Unused volumes.
- Build cache.
- Remaining stopped containers.

**Note:** Docker's default networks are retained.

## 5. One-Command Complete Cleanup

You can combine both commands into one:

```powershell
docker rm -f (docker ps -aq); docker system prune -a --volumes -f
```

This is the recommended command when you want to remove all existing containers and clean unused Docker resources.

## 6. Verify Docker Cleanup

Run these commands individually:

### Check Containers

```powershell
docker ps -a
```

### Check Images

```powershell
docker images
```

### Check Volumes

```powershell
docker volume ls
```

### Check Networks

```powershell
docker network ls
```

### Check Disk Usage

```powershell
docker system df
```

## 7. Expected Result

| Resource | Expected Status |
|---|---|
| Running Containers | 0 |
| Stopped Containers | 0 |
| Docker Images | 0 |
| Docker Volumes | 0 |
| Custom Networks | Removed |
| Build Cache | Cleaned |

Only Docker's default networks should remain.

## 8. Important Warnings

Before executing the cleanup commands, understand the following:

- All Docker containers will be deleted.
- All unused Docker images will be deleted.
- Docker-managed database volumes will be permanently deleted.
- Build cache will be removed.
- Custom unused Docker networks will be removed.
- Running applications inside Docker containers will stop.

**Your local project source code, GitHub repositories, and normal files will remain untouched.**

## 9. Final Notes

After cleanup, Docker Desktop will remain installed and operational.

You can build new Docker images, create containers, and run your projects whenever needed.

To start working on a project again, use its Docker Compose configuration:

```powershell
docker compose up -d --build
```

To stop a project's containers later:

```powershell
docker compose down
```

**Remember:** Docker cleanup does not uninstall Docker Desktop. It only removes Docker resources.