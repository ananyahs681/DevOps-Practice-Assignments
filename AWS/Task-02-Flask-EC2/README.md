# Task 2: Deploy a Python Flask Application on AWS EC2

## Overview

This task demonstrates deploying a simple Python Flask web application on an AWS EC2 instance and accessing it through its public IPv4 address.

## AWS Infrastructure

| Configuration | Details |
|---|---|
| Cloud Provider | Amazon Web Services (AWS) |
| Service | EC2 |
| Instance Name | task2-flask-server |
| Instance ID | i-082b83ba8d7621bfe |
| Instance Type | t2.micro |
| Operating System | Ubuntu 26.04.1 LTS |
| Region | Asia Pacific (Mumbai) – ap-south-1 |
| Public IPv4 | 65.2.83.71 |
| SSH Username | ubuntu |

## Technologies Used

- AWS EC2
- Ubuntu Linux
- Python 3.14.4
- pip 25.1.1
- Flask 3.1.3
- Werkzeug 3.1.9
- tmux 3.6

## Implementation Steps

### 1. Launch the EC2 Instance

- Launched an EC2 instance named `task2-flask-server`.
- Selected Ubuntu 26.04.1 LTS with instance type `t2.micro`.
- Configured the security group to allow:
  - SSH – TCP port 22
  - HTTP – TCP port 80

### 2. Connect to EC2 Using SSH

Connected to the instance from the local machine using the downloaded `.pem` key pair.

```bash
chmod 400 ~/Downloads/key-pair-ubuntu.pem

ssh -i ~/Downloads/key-pair-ubuntu.pem ubuntu@65.2.83.71
```

### 3. Install Python and Required Packages

Updated the package repositories and installed Python, pip, and virtual environment support.

```bash
sudo apt update
sudo apt upgrade -y

sudo apt install python3 python3-pip python3-venv -y
```

Verified the Python and pip installations.

### 4. Set Up the Flask Application

Created a project directory and initialized a Python virtual environment.

```bash
mkdir ~/flask-app
cd ~/flask-app

python3 -m venv venv
source venv/bin/activate

pip install flask
```

### 5. Create the Flask Application

Created `app.py` with the following code:

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return "Hello, Ananya!"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=80)
```

The application listens on `0.0.0.0` so it can receive requests through the EC2 instance's network interface.

### 6. Run the Flask Application

Used tmux to keep the application running in a terminal session.

```bash
tmux new -s flask-app

cd ~/flask-app

sudo venv/bin/python app.py
```

The Flask application started successfully and listened on port 80.

### 7. Verify the Application

Opened the following URL in a web browser:

**http://65.2.83.71/**

Expected response:

```text
Hello, Ananya!
```

Successfully accessed the Flask application through the EC2 instance's public IPv4 address.

## Screenshots

The `screenshots/` directory contains the implementation evidence:

| Screenshot | Description |
|---|---|
| 01-ec2-instance.png | EC2 instance configuration |
| 02-ssh-connection.png | SSH connection to EC2 |
| 03-python-flask-installation.png | Python, pip, and Flask installation |
| 04-flask-application-code.png | Flask application source code |
| 05-flask-server-running.png | Flask server running on port 80 |
| 06-browser-output.png | Successful browser response |

## Key Learnings

- Launching and configuring an AWS EC2 instance.
- Connecting to a Linux server using SSH and a PEM key pair.
- Installing Python and managing dependencies using a virtual environment.
- Building and running a basic Flask web application.
- Configuring network access through EC2 security groups.
- Using tmux to maintain a running application session.
- Accessing a deployed web application through its public IP address.

## Note

The Flask built-in development server was used for this learning assignment. For production deployments, a production WSGI server and an appropriate reverse proxy should be configured.