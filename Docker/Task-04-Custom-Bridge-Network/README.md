# Docker Task 4: Custom Bridge Network

## 1. Objective

The objective of this task is to create a custom Docker bridge network and deploy two separate containers connected to it.

A Python Flask application runs in one container and a Redis database runs in another. The Flask application communicates with Redis using the container hostname `redis` through Docker's custom bridge network.

This demonstrates container networking, service discovery, and communication between containers without relying on manually configured IP addresses.

## 2. Technologies Used

- Docker
- Docker Bridge Networking
- Python 3.9
- Flask
- Redis 7
- Docker CLI

## 3. Project Structure

```text
Task-04-Custom-Bridge-Network/
├── app.py
├── requirements.txt
├── Dockerfile
├── README.md
└── screenshots/
    ├── 01-custom-network.png
    ├── 02-flask-image-build.png
    ├── 03-redis-container.png
    ├── 04-flask-container.png
    ├── 05-network-inspect.png
    └── 06-communication-test.png
```

## 4. Flask Application

The `app.py` file contains a Flask application that connects to Redis.

The Redis hostname is configured as `redis`, which allows the Flask container to resolve and communicate with the Redis container through the custom Docker network.

Whenever the home page is accessed, the Redis `INCR` command increments the page visit counter.

Example response:

```text
Welcome! You have visited this page 1 times.
Welcome! You have visited this page 2 times.
```

## 5. Requirements File

The `requirements.txt` file contains the application dependencies:

```text
Flask==3.1.2
redis==6.4.0
```

## 6. Dockerfile

The Dockerfile defines the image for the Flask application.

It performs the following operations:

- Uses the lightweight `python:3.9-slim` base image.
- Sets `/app` as the working directory.
- Copies the requirements file.
- Installs the required Python dependencies.
- Copies the Flask application into the image.
- Exposes port `5000`.
- Starts the Flask application.

## 7. Build the Flask Docker Image

Build the image using:

```bash
docker build -t flask-app .
```

The image is tagged as `flask-app` and is used to create the Flask container.

## 8. Create a Custom Bridge Network

Create a custom Docker bridge network:

```bash
docker network create --driver bridge custom-network
```

Verify the network:

```bash
docker network ls
```

The custom network provides connectivity between the Flask and Redis containers.

## 9. Run the Redis Container

Start the Redis container and attach it to the custom network:

```bash
docker run --network custom-network \
  -d \
  --name redis \
  redis:7-alpine
```

Redis listens on port `6379` inside the container.

## 10. Run the Flask Container

Start the Flask container on the same custom network:

```bash
docker run --network custom-network \
  -d \
  --name flask-app \
  -p 5003:5000 \
  flask-app
```

The port mapping exposes host port `5003` and forwards requests to port `5000` inside the Flask container.

Both containers are attached to `custom-network`.

## 11. Verify Container Networking

Check the running containers:

```bash
docker ps
```

Inspect the custom network:

```bash
docker network inspect custom-network
```

The network inspection confirms that both `flask-app` and `redis` are connected to the same custom bridge network.

The containers receive IP addresses within the network subnet. Docker also provides hostname-based service discovery, allowing Flask to connect to Redis using the hostname `redis`.

## 12. Test Flask and Redis Communication

Access the Flask application:

```bash
curl http://localhost:5003
```

Run the command multiple times to verify that the visit counter increments.

Check the counter stored in Redis:

```bash
docker exec redis redis-cli GET counter
```

The returned value should match the number of visits recorded by the application.

## 13. Screenshots and Verification

The `screenshots/` directory contains evidence of the implementation:

| Screenshot | Description |
|---|---|
| `01-custom-network.png` | Creation and listing of the custom bridge network |
| `02-flask-image-build.png` | Successful Flask Docker image build |
| `03-redis-container.png` | Redis container running |
| `04-flask-container.png` | Flask container running |
| `05-network-inspect.png` | Both containers attached to the custom network |
| `06-communication-test.png` | Flask responses and Redis counter verification |

## 14. Result

Successfully created a custom Docker bridge network and deployed Flask and Redis containers connected to it.

Verified that:

- A custom bridge network named `custom-network` was created.
- The Flask and Redis containers are attached to the same network.
- Flask communicates with Redis using the hostname `redis`.
- Docker provides container name-based service discovery.
- The Flask application is accessible through `http://localhost:5003`.
- Redis stores and increments the page visit counter.

**Docker Task 4 completed successfully.**
