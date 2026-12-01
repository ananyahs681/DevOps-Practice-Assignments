# Docker Task 9: Shared Volume Between Multiple Containers

## Objective
Create a Docker named volume and mount it into two separate containers. Verify that a file created in one container can be accessed from the other container using the shared volume.

## Technologies Used
- Docker
- Flask
- Redis
- Docker Named Volumes

## Configuration

| Component | Value |
|---|---|
| Named volume | shared-volume |
| Flask container | task9-flask-app |
| Flask image | flask-app:latest |
| Redis container | task9-redis |
| Redis image | redis:7-alpine |
| Mount path | /data |
| Shared file | shared-file.txt |

## Implementation

### 1. Create the named volume

```bash
docker volume create shared-volume
docker volume inspect shared-volume
```

### 2. Run the Flask container

```bash
docker run -d \
  --name task9-flask-app \
  -v shared-volume:/data \
  flask-app:latest
```

### 3. Run the Redis container

```bash
docker run -d \
  --name task9-redis \
  -v shared-volume:/data \
  redis:7-alpine
```

Both containers mount the same named volume at `/data`.

### 4. Create a file inside the Flask container

```bash
docker exec task9-flask-app sh -c \
  "echo 'Hello from Flask container - Shared Docker Volume Task 9' > /data/shared-file.txt"
```

Verify the file:

```bash
docker exec task9-flask-app cat /data/shared-file.txt
```

### 5. Access the file from the Redis container

```bash
docker exec task9-redis cat /data/shared-file.txt
```

Expected output:

```text
Hello from Flask container - Shared Docker Volume Task 9
```

The same file created inside the Flask container is accessible from the Redis container.

## Screenshots

| Screenshot | Description |
|---|---|
| 01-shared-volume-created.png | Named volume creation and inspection |
| 02-flask-container.png | Flask container and volume mount |
| 03-redis-container.png | Redis container and volume mount |
| 04-file-created-in-flask.png | File creation and verification in Flask |
| 05-shared-file-accessed-from-redis.png | Accessing the shared file from Redis |

## Conclusion

Successfully created a Docker named volume and mounted it into two independent containers. A file created inside the Flask container was successfully accessed from the Redis container.

This demonstrates how Docker named volumes allow multiple containers to share persistent data.
