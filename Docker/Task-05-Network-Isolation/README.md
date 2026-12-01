# Docker Task 5: Network Isolation

## 1. Objective

The objective of this task is to create two separate Docker bridge networks and deploy an Nginx container in each network.

The two Nginx containers are connected to different bridge networks, demonstrating how Docker provides network isolation between containers.

This task covers Docker bridge networking, container isolation, network inspection, and exposing container services through host ports.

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
```

## 4. Create Docker Bridge Networks

Create the first bridge network:

```bash
docker network create --driver bridge network-1
```

Create the second bridge network:

```bash
docker network create --driver bridge network-2
```

Verify the networks:

```bash
docker network ls
```

Two independent user-defined bridge networks are created:

- `network-1`
- `network-2`

## 5. Run the First Nginx Container

Start the first Nginx container and connect it to `network-1`:

```bash
docker run -d \
  --network network-1 \
  -p 8081:80 \
  --name nginx-container-1 \
  nginx:latest
```

The container is connected to `network-1`.

Port mapping:

- Host port: 8081
- Container port: 80

## 6. Run the Second Nginx Container

Start the second Nginx container and connect it to `network-2`:

```bash
docker run -d \
  --network network-2 \
  -p 8082:80 \
  --name nginx-container-2 \
  nginx:latest
```

The container is connected to `network-2`.

Port mapping:

- Host port: 8082
- Container port: 80

## 7. Verify Running Containers

List the running Docker containers:

```bash
docker ps
```

The output confirms that both Nginx containers are running with their respective port mappings.

## 8. Test Network Isolation

To verify network isolation, use a temporary BusyBox container connected to `network-1` and attempt to reach `nginx-container-2`.

Execute:

```bash
docker run --rm \
  --network network-1 \
  busybox:1.36 \
  ping -c 3 nginx-container-2
```

Expected output:

```text
ping: bad address 'nginx-container-2'
```

The hostname cannot be resolved because `nginx-container-2` belongs to a different user-defined bridge network.

This demonstrates that containers on separate user-defined bridge networks cannot communicate through Docker's automatic container-name resolution unless they share a network.

The temporary BusyBox container is automatically removed after the command finishes.

## 9. Inspect Docker Networks

Inspect the first network:

```bash
docker network inspect network-1
```

The output confirms that `nginx-container-1` is connected to `network-1`.

Inspect the second network:

```bash
docker network inspect network-2
```

The output confirms that `nginx-container-2` is connected to `network-2`.

Each network contains only its respective Nginx container.

## 10. Verify Nginx Accessibility

Access the first Nginx service:

```bash
curl http://localhost:8081
```

Access the second Nginx service:

```bash
curl http://localhost:8082
```

Both commands return the default Nginx welcome page.

The services are accessible from the host machine through their published ports, even though the containers belong to separate Docker networks.

## 11. Screenshots and Verification

The `screenshots/` directory contains evidence of the implementation.

| Screenshot | Description |
|---|---|
| 01-bridge-networks.png | Creation and listing of both Docker bridge networks |
| 02-nginx-container-1.png | First Nginx container running in network-1 |
| 03-nginx-container-2.png | Second Nginx container running in network-2 |
| 04-network-isolation.png | Failed ping attempt across separate networks |
| 05-network-inspection.png | Network inspection showing separate container membership |
| 06-nginx-accessibility.png | Successful access to both Nginx services |

## 12. Result

Successfully created two independent Docker bridge networks and deployed an Nginx container in each network.

The following were verified:

- Created two user-defined bridge networks named `network-1` and `network-2`.
- Deployed `nginx-container-1` in `network-1`.
- Deployed `nginx-container-2` in `network-2`.
- Verified that cross-network hostname resolution fails.
- Confirmed that each network contains only its respective Nginx container.
- Accessed the first Nginx service through `http://localhost:8081`.
- Accessed the second Nginx service through `http://localhost:8082`.

Docker Task 5 completed successfully.
