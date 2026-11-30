# Docker Task 2: Flask and Redis using Docker Compose

## 1. Objective

Deploy a Python Flask application and a Redis database together using Docker Compose.

The Flask application connects to Redis to maintain a page visit counter. Every time a user refreshes the application, the counter increments and displays the updated number of visits.

This task demonstrates multi-container application deployment and container-to-container communication using Docker Compose networking.

## 2. Technologies Used

- Python 3.9
- Flask
- Redis 7
- Docker
- Docker Compose

## 3. Project Structure

```text
Task-02-Flask-Redis-Compose/
├── app.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── README.md
└── screenshots/
    ├── 01-flask-app.png
    ├── 02-dockerfile.png
    ├── 03-compose-config.png
    ├── 04-compose-running.png
    ├── 05-redis-counter.png
    └── 06-browser-verification.png
```

## 4. Application Architecture

The application consists of two services:

### Flask Web Application
- Runs inside a Docker container.
- Listens on port `5000` inside the container.
- Exposes the application on host port `5002`.
- Connects to Redis using the hostname `redis`.

### Redis Database
- Runs inside a separate Docker container.
- Uses port `6379` for Redis communication.
- Stores the page visit counter.

### Application Flow

```text
             User's Browser
                    |
             localhost:5002
                    |
          Flask Application
          (Docker Container)
                    |
             Redis Service
          (Docker Container)
                    |
          Stores Visit Counter
```

Both containers communicate through the default Docker Compose network.

## 5. Flask Application

The `app.py` file contains the Flask application.

The application uses the Redis Python client to connect to the Redis service. The Redis hostname is configured through the `REDIS_HOST` environment variable, which is set to `redis` in the Docker Compose configuration.

Whenever the home page is accessed, the Redis `INCR` command increments the counter.

Example responses:

```text
Hello Docker! This page has been visited 1 times.
Hello Docker! This page has been visited 2 times.
Hello Docker! This page has been visited 3 times.
```

## 6. Requirements File

The `requirements.txt` file contains the Python dependencies:

```text
Flask==3.1.2
redis==6.4.0
```

These dependencies are installed inside the Flask Docker image during the build process.

## 7. Dockerfile

The Dockerfile defines the image used to run the Flask application.

It performs the following operations:

- Uses the lightweight `python:3.9-slim` base image.
- Sets `/app` as the working directory.
- Copies the requirements file.
- Installs the required Python dependencies.
- Copies the Flask application into the image.
- Exposes port `5000`.
- Starts the Flask application.

## 8. Docker Compose Configuration

The `docker-compose.yml` file defines two services.

### Web Service

- Builds the Flask application image using the local Dockerfile.
- Maps host port `5002` to container port `5000`.
- Sets `REDIS_HOST` to `redis`.
- Depends on the Redis service.

### Redis Service

- Uses the official `redis:7-alpine` image.
- Runs as a separate container.
- Makes Redis available to the Flask application on port `6379` through the Compose network.

Docker Compose automatically creates a network for the services. The Flask application can reach Redis using the service name `redis`, without requiring a manually configured IP address.

## 9. Build and Run the Application

Navigate to the project directory:

```bash
cd Docker/Task-02-Flask-Redis-Compose
```

Build the image and start both containers in detached mode:

```bash
docker compose up -d --build
```

Check the running services:

```bash
docker compose ps
```

View the application and Redis logs:

```bash
docker compose logs
```

## 10. Access the Application

Open the following URL in a web browser:

```text
http://localhost:5002
```

Refresh the page multiple times to verify that the visit counter increments.

The host port is configured as `5002` because port `5001` was already in use on the host machine. The Flask application continues to listen on port `5000` inside its container.

## 11. Verify Redis Functionality

Check whether Redis is responding:

```bash
docker exec flask-redis-db redis-cli PING
```

Expected output:

```text
PONG
```

Retrieve the stored visit counter:

```bash
docker exec flask-redis-db redis-cli GET counter
```

The output displays the current counter value stored in Redis. Repeatedly refreshing the Flask application increases this value.

## 12. Stop and Remove Containers

To stop and remove the containers and the Compose-created network, run:

```bash
docker compose down
```

This removes the containers and default network created by Docker Compose.

## 13. Screenshots and Verification

The `screenshots/` directory contains evidence of the implementation:

| Screenshot | Description |
|---|---|
| `01-flask-app.png` | Flask application source code |
| `02-dockerfile.png` | Dockerfile configuration |
| `03-compose-config.png` | Docker Compose configuration |
| `04-compose-running.png` | Running Flask and Redis containers |
| `05-redis-counter.png` | Redis counter verification |
| `06-browser-verification.png` | Application running in the browser |

## 14. Result

Successfully containerized a Python Flask application and deployed it alongside Redis using Docker Compose.

Verified that:

- Both Flask and Redis services run in separate containers.
- Docker Compose starts and manages both services.
- Flask communicates with Redis using the service hostname `redis`.
- Redis stores the page visit counter.
- Refreshing the application increments the counter.
- The application is accessible through `http://localhost:5002`.

**Docker Task 2 completed successfully.**
