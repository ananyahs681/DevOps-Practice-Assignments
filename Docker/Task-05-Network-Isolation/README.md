# Docker Task 5: Network Isolation

## 1. Objective

The objective of this task is to create two separate Docker bridge networks and deploy an Nginx container in each network.

The Nginx containers are isolated from each other because they are connected to different bridge networks.

This demonstrates Docker network isolation, container connectivity, network inspection, and publishing container ports to the host machine.

## 2. Technologies Used

- Docker
- Docker Bridge Networking
- Nginx
- BusyBox
- Docker CLI

## 3. Project Structure

```text
Task-05-Network-Isolation/
├── README.md
└── screenshots/
    ├── 01-bridge-networks.png
    ├── 02-nginx-container-1.png
    ├── 03-nginx-container-2.png
    ├── 04-network-isolation.png
    ├── 05-network-inspection.png
    └── 06-nginx-accessibility.png


## 4. Create Two Separate Bridge Networks

Create the first bridge network:

    docker network create --driver bridge network-1

Create the second bridge network:

    docker network create --driver bridge network-2

Verify the networks:

    docker network ls

The two networks are independent Docker bridge networks.

## 5. Run the First Nginx Container

Start an Nginx container connected to network-1:

    docker run -d \
      --network network-1 \
      -p 8081:80 \
      --name nginx-container-1 \
      nginx:latest

The container is connected only to network-1.

Port 8081 on the host machine is mapped to port 80 inside the container.

## 6. Run the Second Nginx Container

Start another Nginx container connected to network-2:

    docker run -d \
      --network network-2 \
      -p 8082:80 \
      --name nginx-container-2 \
      nginx:latest

The second container is connected only to network-2.

Port 8082 on the host machine is mapped to port 80 inside the container.

## 7. Verify Running Containers

Check the running containers:

    docker ps

The output confirms that both Nginx containers are running and their host ports are mapped correctly.

## 8. Test Network Isolation

Attempt to reach the second Nginx container from network-1 using a temporary BusyBox container:

    docker run --rm \
      --network network-1 \
      busybox:1.36 \
      ping -c 3 nginx-container-2

Expected result:

    ping: bad address 'nginx-container-2'

The hostname cannot be resolved because nginx-container-2 is connected to a different bridge network.

This demonstrates that containers on separate user-defined bridge networks are isolated from each other unless they are explicitly connected to a shared network.

## 9. Inspect Both Networks

Inspect the first network:

    docker network inspect network-1

The inspection confirms that nginx-container-1 is connected to network-1.

Inspect the second network:

    docker network inspect network-2

The inspection confirms that nginx-container-2 is connected to network-2.

Each network contains only its respective Nginx container.

## 10. Verify Nginx Accessibility

Access the first Nginx service:

    curl http://localhost:8081

Access the second Nginx service:

    curl http://localhost:8082

Both commands return the default Nginx welcome page.

The services are accessible from the host machine through their published ports even though the containers are isolated from each other at the Docker network level.

## 11. Screenshots and Verification

The screenshots/ directory contains evidence of the implementation:

| Screenshot | Description |
|---|---|
| 01-bridge-networks.png | Creation and listing of both bridge networks |
| 02-nginx-container-1.png | First Nginx container running in network-1 |
| 03-nginx-container-2.png | Second Nginx container running in network-2 |
| 04-network-isolation.png | Failed ping attempt across separate networks |
| 05-network-inspection.png | Inspection showing separate network membership |
| 06-nginx-accessibility.png | Successful access to both Nginx services |

## 12. Result

Successfully created two separate Docker bridge networks and deployed an Nginx container in each network.

Verified that:

- Two bridge networks named network-1 and network-2 were created.
- nginx-container-1 is connected to network-1.
- nginx-container-2 is connected to network-2.
- The containers cannot resolve each other's hostnames across the separate networks.
- Each network contains only its respective Nginx container.
- The first Nginx service is accessible through http://localhost:8081.
- The second Nginx service is accessible through http://localhost:8082.

Docker Task 5 completed successfully.
