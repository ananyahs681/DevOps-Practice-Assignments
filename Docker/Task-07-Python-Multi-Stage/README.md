# Docker Task 7: Python Flask Multi-Stage Build

## Objective

Create and containerize a Python Flask application using a Docker multi-stage build.

The objective is to separate the dependency installation stage from the final application stage, producing a functional Docker image with the Flask application and its required dependencies.

## Technologies Used

- Python 3.9
- Flask 2.3.3
- Docker
- Docker Multi-Stage Builds

## Project Structure

```text
Task-07-Python-Multi-Stage/
├── app.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── README.md
└── screenshots/
    ├── 01-project-files.png
    ├── 02-flask-dockerfile.png
    ├── 03-docker-image-build.png
    ├── 04-flask-container.png
    ├── 05-container-logs.png
    └── 06-browser-verification.png
```

## Application Details

A simple Flask application was developed with a root endpoint (`/`).

When accessed, the application returns:

```text
Hello, Docker
```

The Flask application listens on port `5000` and is configured to accept connections from all network interfaces using `0.0.0.0`.

## Dependencies

The application dependency is specified in `requirements.txt`:

```text
flask==2.3.3
```

## Dockerfile – Multi-Stage Build

The Dockerfile uses two stages based on Python 3.9 slim images.

### Stage 1: Build Stage

- Uses `python:3.9-slim` as the base image.
- Sets `/app` as the working directory.
- Copies `requirements.txt` into the working directory.
- Installs Flask and its dependencies into `/install` using pip.
- Copies the Flask application source code into the build stage.

### Stage 2: Production Stage

- Uses a fresh `python:3.9-slim` base image.
- Sets `/app` as the working directory.
- Copies the installed dependencies from `/install` in the build stage into `/usr/local`.
- Copies `app.py` from the build stage.
- Exposes port `5000`.
- Starts the Flask application using `python app.py`.

This approach demonstrates how dependencies and application files can be transferred between build stages while keeping the final image separate from the build environment.

## Build the Docker Image

Run the following command from the project directory:

```bash
docker build -t python-flask-multi-stage .
```

Verify the image:

```bash
docker images python-flask-multi-stage
```

## Run the Docker Container

The Mac host's port `5000` and other assignment containers' ports were already in use. Therefore, host port `5004` was mapped to the application's container port `5000`.

Run the container:

```bash
docker run -d \
  --name python-flask-app \
  -p 5004:5000 \
  python-flask-multi-stage
```

## Verify the Container

Check the running container and port mapping:

```bash
docker ps
```

View the application logs:

```bash
docker logs python-flask-app
```

Test the Flask application using curl:

```bash
curl http://localhost:5004
```

Expected response:

```text
Hello, Docker
```

The application can also be accessed through a web browser:

```text
http://localhost:5004
```

## Screenshots

The following screenshots demonstrate the implementation and successful verification of the task.

| Screenshot | Description |
|---|---|
| ![Project Files](screenshots/01-project-files.png) | Project files and directory structure |
| ![Flask Dockerfile](screenshots/02-flask-dockerfile.png) | Python Flask multi-stage Dockerfile |
| ![Docker Image Build](screenshots/03-docker-image-build.png) | Successful Docker image build |
| ![Flask Container](screenshots/04-flask-container.png) | Running container and port mapping |
| ![Container Logs](screenshots/05-container-logs.png) | Flask application startup logs |
| ![Browser Verification](screenshots/06-browser-verification.png) | Flask application response in the browser |

## Result

Successfully developed and containerized a Python Flask application using Docker multi-stage builds.

The Docker image was built successfully, the container was started with the required application port exposed, and the response `Hello, Docker` was verified using both curl and a web browser.

**Docker Task 7: Python Flask Multi-Stage Build – Completed.**
