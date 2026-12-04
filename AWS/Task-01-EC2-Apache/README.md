# Task 1 – Deploy a Simple Web Page on Amazon EC2

## Objective
Launch an Amazon EC2 instance, connect using SSH, install Apache HTTP Server, and host a static HTML web page accessible through the instance's public IP.

## AWS Environment

| Configuration | Details |
|---|---|
| Cloud Provider | AWS |
| Region | Mumbai (ap-south-1) |
| Instance Name | task1-apache-server |
| Instance Type | t2.micro |
| Operating System | Amazon Linux 2023 |
| Instance ID | i-090555db4d3aff907 |
| Public IP | 35.154.209.226 |
| Web Server | Apache HTTP Server (httpd) |

## Prerequisites
- AWS account
- EC2 key pair (.pem file)
- Security group inbound rules:
  - SSH (TCP 22) – My IP
  - HTTP (TCP 80) – 0.0.0.0/0

## Implementation Steps

### 1. Launch EC2 Instance
Created an EC2 instance using Amazon Linux 2023 with instance type t2.micro in the Mumbai region.

### 2. Connect through SSH

```bash
chmod 400 ~/Downloads/key-pair.pem
ssh -i ~/Downloads/key-pair.pem ec2-user@35.154.209.226
```

### 3. Update Packages

```bash
sudo dnf update -y
```

### 4. Install Apache

```bash
sudo dnf install -y httpd
```

### 5. Start and Enable Apache

```bash
sudo systemctl start httpd
sudo systemctl enable httpd
sudo systemctl status httpd
```

Expected status: active (running).

### 6. Create HTML Web Page

```bash
echo "<html><h1>Hello, World! Welcome to my EC2 Instance</h1></html>" | sudo tee /var/www/html/index.html
```

### 7. Verify Deployment

Open in a browser:

http://35.154.209.226/

Expected output: **Hello, World! Welcome to my EC2 Instance**

## Screenshots

All implementation screenshots are stored in the `screenshots/` directory:

1. 01-ec2-instance.png
2. 02-ssh-connection.png
3. 03-package-update-apache-install.png
4. 04-apache-service-running.png
5. 05-browser-output.png

## Notes
- Amazon Linux 2023 was used, with `dnf` as its package manager.
- Apache was installed and configured manually through SSH.
- The public IP is temporary and may change if the instance is stopped and started.

## Outcome
Successfully deployed and verified a static HTML web page using Apache HTTP Server on an Amazon EC2 instance.