
# AWS Task 05 – Dockerized Web Application Deployment on EC2

## 1. Project Overview

This project demonstrates the deployment of containerized web applications on Amazon EC2 instances using Docker.

Two Ubuntu EC2 instances were provisioned in the same public subnet. Docker installation and service initialization were automated using EC2 User Data.

Nginx was deployed on both instances using Docker host networking. Apache Tomcat 9 was subsequently deployed using bridge networking on the first instance and host networking on the second instance.

The implementation demonstrates the practical differences between Docker bridge and host networking, container IP addressing, port publishing, network isolation, and application accessibility.

## 2. Assignment Reference

[Original AWS Task 5 Assignment](https://github.com/mohanDevOps-arch/Skill-Test-1/blob/AWS/Task5.md)

## 3. Objectives

- Provision two Amazon EC2 instances in a public subnet.
- Automate Docker installation using EC2 User Data.
- Verify Docker installation and service availability.
- Deploy Nginx containers using host networking.
- Access Nginx using the public IP addresses of both EC2 instances.
- Deploy Apache Tomcat 9 using bridge networking.
- Deploy Apache Tomcat 9 using host networking.
- Compare container IP addressing and port publishing.
- Verify application accessibility using curl and web browsers.
- Document the complete implementation.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Amazon EC2 | Cloud compute infrastructure |
| Amazon VPC | Network infrastructure |
| Security Groups | Network access control |
| Ubuntu 26.04 LTS | Linux operating system |
| EC2 User Data | Automated instance initialization |
| Cloud-init | Bootstrapping and initialization |
| Docker 29.1.3 | Container runtime |
| Nginx 1.31.10 | Web server |
| Apache Tomcat 9 | Java application server |
| SSH | Remote server administration |
| curl | HTTP response verification |
| ss | Network socket inspection |
| Git and GitHub | Version control and documentation |

## 5. Architecture

```text
                      User / Browser
                            |
                         Internet
                            |
              +-------------+-------------+
              |                           |
              v                           v
       13.203.220.40               15.206.212.47

+-------------------------------------------------------+
|                    AWS VPC                            |
|                                                       |
|              Public Subnet (ap-south-1b)               |
|                                                       |
|  +------------------------+ +------------------------+ |
|  | EC2 Server 01          | | EC2 Server 02          | |
|  | Ubuntu / t2.micro      | | Ubuntu / t2.micro      | |
|  | Private: 172.31.4.12   | | Private: 172.31.1.124  | |
|  |                        | |                        | |
|  | Docker Engine          | | Docker Engine          | |
|  |                        | |                        | |
|  | +--------------------+ | | +--------------------+ | |
|  | | Nginx              | | | | Nginx              | | |
|  | | Host Network       | | | | Host Network       | | |
|  | | Port 80            | | | | Port 80            | | |
|  | +--------------------+ | | +--------------------+ | |
|  |                        | |                        | |
|  | +--------------------+ | | +--------------------+ | |
|  | | Tomcat 9           | | | | Tomcat 9           | | |
|  | | Bridge Network     | | | | Host Network       | | |
|  | | IP: 172.17.0.2     | | | | Shared Host IP     | | |
|  | | Mapping 8080:8080  | | | | Port 8080          | | |
|  | +--------------------+ | | +--------------------+ | |
|  +------------------------+ +------------------------+ |
|                                                       |
+-------------------------------------------------------+
```

Both EC2 instances use the same security group and public subnet.

Nginx uses host networking on both instances. Tomcat uses different networking modes on the two instances to enable a side-by-side comparison without port conflicts.

## 6. AWS Resource Configuration

| Configuration | Server 01 | Server 02 |
|---|---|---|
| Instance Name | task5-docker-server-01 | task5-docker-server-02 |
| Instance ID | i-09760996383997446 | i-03b3f529f4f991c0f |
| Instance Type | t2.micro | t2.micro |
| Operating System | Ubuntu 26.04 LTS | Ubuntu 26.04 LTS |
| Architecture | x86_64 | x86_64 |
| Public IPv4 | 13.203.220.40 | 15.206.212.47 |
| Private IPv4 | 172.31.4.12 | 172.31.1.124 |
| Region | ap-south-1 | ap-south-1 |
| Availability Zone | ap-south-1b | ap-south-1b |
| VPC ID | vpc-016bf64d45b577cc7 | vpc-016bf64d45b577cc7 |
| Subnet ID | subnet-0c0a392026b7c1546 | subnet-0c0a392026b7c1546 |
| Key Pair | key-pair-ubuntu | key-pair-ubuntu |
| Security Group | launch-wizard-8 | launch-wizard-8 |
| IMDSv2 | Required | Required |
| Status Checks | 2/2 passed | 2/2 passed |

The public IP addresses listed above were assigned during the implementation and may change when the instances are stopped and restarted.

## 7. Implementation Steps

### Step 1 – Provision EC2 Instances

Two EC2 instances were launched using the AWS Management Console.

Configuration included:

- Ubuntu 26.04 LTS AMI.
- t2.micro instance type.
- Public subnet.
- Auto-assigned public IPv4 addresses.
- Existing SSH key pair.
- Shared security group.
- EC2 User Data for Docker installation.

Both instances successfully passed their EC2 status checks.

**Screenshot:**

![EC2 Instances](screenshots/01-ec2-instances.png)

### Step 2 – Configure Security Group

The security group was configured to support remote administration and web application access.

| Protocol | Port | Intended Source | Purpose |
|---|---|---|---|
| TCP | 22 | Administrator public IPv4 /32 | SSH access |
| TCP | 80 | 0.0.0.0/0 | Nginx HTTP access |
| TCP | 8080 | Administrator public IPv4 /32 | Tomcat HTTP access |

Outbound traffic was permitted to support package installation and Docker image downloads.

An IPv6-only inbound rule for port 8080 was initially identified. Since the instances use public IPv4 addresses, an appropriate IPv4 inbound rule is required for browser access.

**Screenshot:**

![Security Group](screenshots/02-security-group.png)

### Step 3 – Automate Docker Installation Using User Data

The following shell script was supplied in the EC2 User Data field during instance provisioning.

```bash
#!/bin/bash
apt update -y
apt install -y docker.io
systemctl start docker
systemctl enable docker
```

#### Script Explanation

| Command | Purpose |
|---|---|
| #!/bin/bash | Specifies the shell interpreter |
| apt update -y | Updates the package index |
| apt install -y docker.io | Installs Docker |
| systemctl start docker | Starts the Docker service |
| systemctl enable docker | Enables Docker at system startup |

EC2 User Data executes as root during initial instance initialization. Therefore, sudo is not required inside the script.

This approach eliminates manual Docker installation after connecting to the instances.

**Screenshot:**

![EC2 User Data Script](screenshots/03-user-data-script.png)

### Step 4 – Connect to Both EC2 Instances

Server 01:

```bash
ssh -i ~/Downloads/key-pair-ubuntu.pem ubuntu@13.203.220.40
```

Server 02:

```bash
ssh -i ~/Downloads/key-pair-ubuntu.pem ubuntu@15.206.212.47
```

Separate terminal sessions were used to manage both instances.

The Ubuntu AMI uses ubuntu as the default SSH username.

### Step 5 – Verify Automated Docker Installation

The following commands were executed on both EC2 instances:

```bash
hostname
sudo cloud-init status --wait
docker --version
sudo systemctl is-active docker
sudo systemctl is-enabled docker
sudo docker ps
```

#### Observed Output

```text
status: done

Docker version 29.1.3, build 29.1.3-0ubuntu4.1

active

enabled
```

The Docker container list was initially empty because no containers had been deployed.

The results confirmed that Docker was successfully installed and initialized through EC2 User Data on both instances.

**Server 01:**

![Docker Verification Server 01](screenshots/04-docker-verification-server-01.png)

**Server 02:**

![Docker Verification Server 02](screenshots/05-docker-verification-server-02.png)

### Step 6 – Pull the Nginx Docker Image

The following commands were executed on both instances:

```bash
sudo docker pull nginx:latest
sudo docker images
```

#### Downloaded Image

| Property | Value |
|---|---|
| Image | nginx:latest |
| Image ID | 6a3df739b631 |
| Disk Usage | 243 MB |
| Content Size | 66.8 MB |
| Nginx Version | 1.31.10 |

Image digest:

```text
sha256:6a3df739b6312289e87d70947d900669c1b3087474ece5814b9c01bbf2e6dde3
```

### Step 7 – Deploy Nginx Using Host Networking

Before deploying Nginx, port 80 availability was verified.

```bash
sudo ss -tulpn | grep ':80 '
```

No output was returned, indicating that port 80 was not occupied by a listening service.

The following command was executed on both instances:

```bash
sudo docker run -d --name nginx-host --network host nginx:latest
```

#### Command Explanation

| Parameter | Purpose |
|---|---|
| docker run | Creates and starts a container |
| -d | Runs the container in detached mode |
| --name nginx-host | Assigns the container name |
| --network host | Shares the host network namespace |
| nginx:latest | Specifies the container image |

Host networking does not require explicit Docker port publishing because the application listens directly on the host network stack.

#### Container Verification

```bash
sudo docker ps
sudo docker inspect nginx-host --format '{{.HostConfig.NetworkMode}}'
sudo ss -tulpn | grep ':80 '
curl -I http://localhost
```

Observed network mode:

```text
host
```

Observed HTTP response:

```text
HTTP/1.1 200 OK
Server: nginx/1.31.10
Content-Type: text/html
Content-Length: 896
```

#### Nginx Container Details

| Server | Container ID | Network Mode | Port |
|---|---|---|---|
| Server 01 | 294a3ce357ee | host | 80 |
| Server 02 | 3cc0ed508e33 | host | 80 |

The PORTS column in docker ps was empty because Docker port publishing was not configured.

The ss command confirmed that Nginx processes were listening directly on port 80.

**Server 01:**

![Nginx Host Networking Server 01](screenshots/06-nginx-host-server-01.png)

**Server 02:**

![Nginx Host Networking Server 02](screenshots/07-nginx-host-server-02.png)

### Step 8 – Verify Nginx Through Public IP Addresses

The Nginx welcome page was accessed through the public IPv4 addresses of both EC2 instances.

Server 01:

```text
http://13.203.220.40
```

![Nginx Browser Server 01](screenshots/08-nginx-browser-server-01.png)

Server 02:

```text
http://15.206.212.47
```

![Nginx Browser Server 02](screenshots/09-nginx-browser-server-02.png)

Both Nginx endpoints returned successful HTTP responses.

### Step 9 – Pull the Apache Tomcat 9 Image

The following commands were executed on both instances:

```bash
sudo docker pull tomcat:9
sudo docker images
```

#### Downloaded Image

| Property | Value |
|---|---|
| Image | tomcat:9 |
| Image ID | 8a0ffc533956 |
| Disk Usage | 714 MB |
| Content Size | 191 MB |

Image digest:

```text
sha256:8a0ffc533956a91eb95d7ec80b61dbcc98366e981625ac50d6eed150cb6f19e2
```

Port 8080 availability was verified before deploying Tomcat.

```bash
sudo ss -tulpn | grep ':8080 '
```

### Step 10 – Deploy Tomcat Using Bridge Networking

Tomcat was deployed on Server 01 using Docker bridge networking.

```bash
sudo docker run -d --name tomcat-bridge --network bridge -p 8080:8080 tomcat:9
```

The port publishing option maps port 8080 on the EC2 host to port 8080 inside the container.

#### Verify Container Networking

```bash
sudo docker ps
sudo docker inspect tomcat-bridge --format '{{.HostConfig.NetworkMode}}'
sudo docker inspect tomcat-bridge --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'
sudo docker port tomcat-bridge
```

#### Observed Output

Network mode:

```text
bridge
```

Container IP:

```text
172.17.0.2
```

Port mapping:

```text
8080/tcp -> 0.0.0.0:8080
8080/tcp -> [::]:8080
```

#### Container Configuration

| Property | Value |
|---|---|
| Container Name | tomcat-bridge |
| Container ID | 6bd475b93af5 |
| Network Mode | bridge |
| Container IP | 172.17.0.2 |
| Host Port | 8080 |
| Container Port | 8080 |

#### Bridge Networking Request Flow

```text
User Browser
     |
     v
EC2 Public IP:8080
     |
     v
EC2 Security Group
     |
     v
Host Port 8080
     |
     v
Docker Port Publishing
     |
     v
Docker Bridge Network
     |
     v
172.17.0.2:8080
     |
     v
Apache Tomcat
```

**Screenshot:**

![Tomcat Bridge Networking](screenshots/10-tomcat-bridge-server-01.png)

### Step 11 – Deploy Tomcat Using Host Networking

Tomcat was deployed on Server 02 using Docker host networking.

```bash
sudo docker run -d --name tomcat-host --network host tomcat:9
```

No explicit port publishing was required.

#### Verify Container Networking

```bash
sudo docker ps
sudo docker inspect tomcat-host --format '{{.HostConfig.NetworkMode}}'
sudo docker inspect tomcat-host --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'
sudo docker port tomcat-host
```

Observed network mode:

```text
host
```

Observed container IP output:

```text
invalid IP
```

The host-networked container does not receive a separate container IP address. In the installed Docker version, the inspection command displayed invalid IP for this unassigned address.

The docker port command returned no output because no Docker port publishing was configured.

#### Container Configuration

| Property | Value |
|---|---|
| Container Name | tomcat-host |
| Container ID | 9afb8af9c6f1 |
| Network Mode | host |
| Container IP | No separate assigned IP |
| Application Port | 8080 |
| Port Publishing | Not required |

#### Host Networking Request Flow

```text
User Browser
     |
     v
EC2 Public IP:8080
     |
     v
EC2 Security Group
     |
     v
Host Network Stack
     |
     v
Apache Tomcat:8080
```

**Screenshot:**

![Tomcat Host Networking](screenshots/11-tomcat-host-server-02.png)

### Step 12 – Deploy the Tomcat ROOT Application

The official Tomcat image stores its default web applications in the webapps.dist directory.

To enable the default Tomcat welcome page, the ROOT application was copied into the active webapps directory.

Server 01:

```bash
sudo docker exec tomcat-bridge sh -c 'cp -r /usr/local/tomcat/webapps.dist/ROOT /usr/local/tomcat/webapps/'
```

Server 02:

```bash
sudo docker exec tomcat-host sh -c 'cp -r /usr/local/tomcat/webapps.dist/ROOT /usr/local/tomcat/webapps/'
```

Only the ROOT application was deployed. Tomcat administrative applications were not enabled.

The changes were made inside the running containers and would need to be reapplied if the containers were recreated from the original image.

### Step 13 – Verify Tomcat Listening Ports

The following command was executed on both instances:

```bash
sudo ss -tulpn | grep ':8080 '
```

#### Server 01 – Bridge Networking

Observed listening process:

```text
0.0.0.0:8080    docker-proxy
[::]:8080       docker-proxy
```

Docker's port publishing mechanism exposes the container application through the host port.

#### Server 02 – Host Networking

Observed listening process:

```text
*:8080          java
```

The Java process listens directly on the host network stack.

This demonstrates the difference between Docker port publishing and direct host networking.

### Step 14 – Verify Tomcat HTTP Responses

The following command was executed on both instances:

```bash
curl -I http://localhost:8080
```

Both instances returned:

```text
HTTP/1.1 200
Content-Type: text/html;charset=UTF-8
```

#### Server 01 – Bridge Networking

Browser endpoint:

```text
http://13.203.220.40:8080
```

![Tomcat Bridge Browser Output](screenshots/12-tomcat-browser-server-01.png)

#### Server 02 – Host Networking

Browser endpoint:

```text
http://15.206.212.47:8080
```

![Tomcat Host Browser Output](screenshots/13-tomcat-browser-server-02.png)

## 8. Docker Bridge vs Host Networking

| Feature | Bridge Networking | Host Networking |
|---|---|---|
| Network Namespace | Separate container namespace | Shared host namespace |
| Container IP | Separate assigned IP | No separate assigned IP |
| Port Publishing | Required for this external access | Not required |
| Network Isolation | Provides network separation | Shares host network |
| Docker NAT | Typically used | Not required |
| Observed Port Listener | docker-proxy | java |
| Container Port Conflicts | Can use different published host ports | Applications cannot bind the same address and port simultaneously |
| Deployment in This Project | Server 01 | Server 02 |

Bridge networking provides container-level network separation and flexible port publishing.

Host networking removes the separate container network namespace and allows applications to use the host network stack directly.

## 9. Final Container Deployment

### Server 01

| Container | Image | Network Mode | Port |
|---|---|---|---|
| nginx-host | nginx:latest | host | 80 |
| tomcat-bridge | tomcat:9 | bridge | 8080:8080 |

![Final Containers Server 01](screenshots/14-final-containers-server-01.png)

### Server 02

| Container | Image | Network Mode | Port |
|---|---|---|---|
| nginx-host | nginx:latest | host | 80 |
| tomcat-host | tomcat:9 | host | 8080 |

![Final Containers Server 02](screenshots/15-final-containers-server-02.png)

Both Nginx and Tomcat were deployed concurrently on each instance using different application ports.

## 10. Application Verification Summary

| Test | Server 01 | Server 02 |
|---|---|---|
| EC2 Status Checks | Passed | Passed |
| Cloud-init Completion | Done | Done |
| Docker Installation | Successful | Successful |
| Docker Service | Active | Active |
| Docker Startup Configuration | Enabled | Enabled |
| Nginx Container | Running | Running |
| Nginx Network Mode | host | host |
| Nginx HTTP Response | 200 OK | 200 OK |
| Tomcat Container | Running | Running |
| Tomcat Network Mode | bridge | host |
| Tomcat HTTP Response | 200 | 200 |

## 11. Troubleshooting and Observations

### Observation 1 – IPv6 Security Group Rule

An IPv6-only inbound rule was initially identified for port 8080.

Because both EC2 instances were assigned public IPv4 addresses, IPv4 access requires a matching IPv4 security group rule.

### Observation 2 – Empty PORTS Column

Host-networked containers displayed an empty PORTS column in docker ps.

This is expected because the containers use the host network namespace without Docker port publishing.

### Observation 3 – Invalid IP Output

Inspecting the host-networked Tomcat container returned:

```text
invalid IP
```

This represented the absence of a separately assigned container IP in the observed Docker version. The container was running successfully and returned HTTP 200.

### Observation 4 – Tomcat Default Web Application

The Tomcat ROOT application was copied from webapps.dist to webapps to enable the welcome page.

This avoids the missing ROOT application response commonly encountered with the official Tomcat image.

### Observation 5 – SSH Connection Timeout

After successful application verification, the SSH sessions reported:

```text
Operation timed out
client_loop: send disconnect: Broken pipe
```

The timeout occurred after successful HTTP verification.

An SSH session disconnect does not by itself stop detached Docker containers. However, instance and container status should be checked before assuming the applications remain available.

### Observation 6 – Avoiding Port Conflicts

Nginx used port 80, while Tomcat used port 8080.

The two Tomcat networking modes were demonstrated on separate EC2 instances to avoid conflicts involving host port 8080.

## 12. Security Considerations

- SSH access should be restricted to the administrator's public IPv4 address.
- Tomcat port 8080 should be restricted to authorized testing clients.
- Only the default Tomcat ROOT application was deployed.
- SSH private keys and AWS credentials must not be committed to GitHub.
- IMDSv2 was required on both instances.
- Host networking reduces container network isolation.
- Production deployments should use appropriate network segmentation, TLS, monitoring, and hardened container configurations.
- Mutable image tags such as latest should be replaced with pinned versions or digests when reproducibility is required.

## 13. Cost Management and Resource Cleanup

This implementation uses two EC2 instances, EBS storage, and public IPv4 addresses.

To avoid unnecessary charges, EC2 instances should be stopped or terminated when the implementation and documentation are complete.

Stopping instances stops instance compute usage charges, but EBS storage charges may continue.

Terminating instances permanently removes the instances and may delete their root EBS volumes, depending on the configured deletion policy.

The Docker containers were created without explicit restart policies. Enabling the Docker service at boot does not guarantee that these containers automatically restart after an instance reboot.

If the instances are restarted, the existing containers can be started using:

Server 01:

```bash
sudo docker start nginx-host tomcat-bridge
```

Server 02:

```bash
sudo docker start nginx-host tomcat-host
```

Public IP addresses may change after stopping and restarting the instances.

## 14. Project Directory Structure

```text
Task-05-EC2-Docker-Networking/
├── README.md
└── screenshots/
    ├── 01-ec2-instances.png
    ├── 02-security-group.png
    ├── 03-user-data-script.png
    ├── 04-docker-verification-server-01.png
    ├── 05-docker-verification-server-02.png
    ├── 06-nginx-host-server-01.png
    ├── 07-nginx-host-server-02.png
    ├── 08-nginx-browser-server-01.png
    ├── 09-nginx-browser-server-02.png
    ├── 10-tomcat-bridge-server-01.png
    ├── 11-tomcat-host-server-02.png
    ├── 12-tomcat-browser-server-01.png
    ├── 13-tomcat-browser-server-02.png
    ├── 14-final-containers-server-01.png
    └── 15-final-containers-server-02.png
```

## 15. Key Learnings

- Provisioning multiple EC2 instances.
- Automating software installation using EC2 User Data.
- Understanding cloud-init initialization.
- Managing Docker services using systemctl.
- Pulling and running Docker images.
- Deploying containerized Nginx and Apache Tomcat applications.
- Understanding Docker bridge and host networking.
- Inspecting container IP addresses and network modes.
- Understanding Docker port publishing.
- Identifying listening processes using ss.
- Verifying application responses using curl.
- Troubleshooting container networking and SSH connectivity.
- Managing AWS resource costs.
- Documenting cloud infrastructure and container deployments.

## 16. Result

Successfully provisioned two Amazon EC2 instances and automated Docker installation using EC2 User Data.

Nginx was deployed using host networking on both instances.

Apache Tomcat 9 was deployed using bridge networking on Server 01 and host networking on Server 02.

Both Nginx and Tomcat returned successful HTTP responses on their respective application ports.

The implementation demonstrates the practical differences between Docker networking modes, container IP allocation, port publishing, and direct host network access.

---

**Author:** Ananya H S

**Assignment:** AWS Task 05 – EC2 Docker Deployment and Networking

**Status:** Implementation Completed
