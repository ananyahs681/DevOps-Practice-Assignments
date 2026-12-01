# Docker Task 6: Node.js Multi-Stage Build

## Objective

Build and containerize a Node.js application using a **Docker multi-stage build**.

The objective is to use separate build and production stages to create a Docker image while keeping the application organized and demonstrating how multi-stage builds work.

## Technologies Used

- Node.js
- Express.js
- Docker
- Docker Multi-Stage Builds

## Project Structure

```text
Task-06-Node-Multi-Stage/
├── Dockerfile
├── .dockerignore
├── package.json
├── server.js
├── README.md
└── screenshots/
    ├── 01-project-files.png
    ├── 02-nodejs-dockerfile.png
    ├── 03-docker-image-build.png
    ├── 04-nodejs-container.png
    ├── 05-container-logs.png
    └── 06-browser-verification.png
```

## Application Details

A simple Node.js application was developed using Express.js.

The application listens on port `3000` and responds to HTTP requests at the root endpoint (`/`) with:

```text
Hello, World!
```

## Dockerfile – Multi-Stage Build

The Dockerfile uses two stages:

### Stage 1: Build Stage

- Uses the `node:16` base image.
- Sets `/app` as the working directory.
- Copies `package.json` and package-lock files, if available.
- Installs application dependencies using `npm install`.
- Copies the application source code into the build stage.

### Stage 2: Production Stage

- Uses the lightweight `node:16-slim` base image.
- Sets `/app` as the working directory.
- Copies the application files and installed dependencies from the build stage.
- Exposes port `3000`.
- Starts the application using `node server.js`.

This demonstrates how multiple stages can be used in a Dockerfile, with the final image based on a separate production stage.

## Build the Docker Image

Run the following command from the project directory:

```bash
docker build -t nodejs-multi-stage-app .
```

Verify that the image was created:

```bash
docker images nodejs-multi-stage-app
```

## Run the Docker Container

Start the container in detached mode and map host port `3000` to container port `3000`:

```bash
docker run -d \
  --name nodejs-app \
  -p 3000:3000 \
  nodejs-multi-stage-app
```

## Verify the Container

Check the running container:

```bash
docker ps
```

View the application logs:

```bash
docker logs nodejs-app
```

Test the application using curl:

```bash
curl http://localhost:3000
```

Expected response:

```text
Hello, World!
```

The application can also be accessed through a web browser:

```text
http://localhost:3000
```

## Screenshots

The following screenshots demonstrate the implementation and verification of the task.

| Screenshot | Description |
|---|---|
| ![Project Files](screenshots/01-project-files.png) | Project files and directory structure |
| ![Dockerfile](screenshots/02-nodejs-dockerfile.png) | Node.js multi-stage Dockerfile |
| ![Docker Image Build](screenshots/03-docker-image-build.png) | Successful Docker image build |
| ![Running Container](screenshots/04-nodejs-container.png) | Running container and port mapping |
| ![Container Logs](screenshots/05-container-logs.png) | Application startup logs |
| ![Browser Verification](screenshots/06-browser-verification.png) | Application response in the browser |

## Result

Successfully created a Node.js application using Express.js and containerized it using a Docker multi-stage build.

The Docker image was built using separate build and production stages, the container was started successfully, and the application response was verified through the browser.

**Docker Task 6: Node.js Multi-Stage Build – Completed.**
