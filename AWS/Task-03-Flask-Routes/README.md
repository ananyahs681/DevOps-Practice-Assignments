# Task 3: Implement Multiple Routes in a Flask Application on AWS EC2

## Overview

This task demonstrates implementing multiple routes in a Python Flask web application, deploying it on an AWS EC2 instance, and verifying each endpoint through a public IPv4 address.

This assignment extends the Flask application deployment completed in Task 2.

## Assignment Reference

[Task 3 – Flask Application Routes](https://github.com/mohanDevOps-arch/Skill-Test-1/blob/AWS/Task3.md)

## AWS Infrastructure

| Configuration | Details |
|---|---|
| Cloud Provider | Amazon Web Services (AWS) |
| Service | EC2 |
| Instance Name | task3-flask-server |
| Instance ID | i-09ab89615f79cdc03 |
| Instance Type | t2.micro |
| Operating System | Ubuntu 26.04.1 LTS |
| Region | Asia Pacific (Mumbai) – ap-south-1 |
| Availability Zone | ap-south-1b |
| Public IPv4 Address | 65.1.112.198 |
| Private IPv4 Address | 172.31.11.123 |
| Security Group | launch-wizard-7 |
| Key Pair | key-pair-ubuntu |
| SSH Username | ubuntu |

## Technologies Used

- AWS EC2
- Ubuntu Linux
- Python 3.14.4
- pip 25.1.1
- Flask 3.1.3
- Werkzeug 3.1.9
- tmux 3.6

## Application Architecture

```text
Client Browser
      |
      | HTTP Request (Port 80)
      v
AWS EC2 Public IPv4 Address
      |
      v
EC2 Security Group
      |
      v
Flask Application
      |
      +-- /         (Homepage)
      +-- /about    (About Page)
      +-- /contact  (Contact Page)
      +-- /status   (Status Page)
```

## Implementation Steps

### 1. Launch and Configure the EC2 Instance

A new Ubuntu EC2 instance was launched because the instance used in Task 2 had been terminated.

The security group was configured to allow the required network traffic:

| Protocol | Port | Purpose |
|---|---|---|
| SSH | 22 | Remote server administration |
| HTTP | 80 | Public access to the Flask application |

### 2. Connect to the EC2 Instance

Verified the existing PEM key and established an SSH connection from the local Mac terminal.

```bash
chmod 400 ~/Downloads/key-pair-ubuntu.pem

ssh -i ~/Downloads/key-pair-ubuntu.pem ubuntu@65.1.112.198
```

### 3. Install Required Packages

Updated the package repositories and installed Python, pip, virtual environment support, and tmux.

```bash
sudo apt update

sudo apt install -y python3 python3-pip python3-venv tmux
```

Verified the installed versions:

```bash
python3 --version
pip3 --version
tmux -V
```

### 4. Create the Flask Project and Virtual Environment

Created a dedicated application directory and Python virtual environment.

```bash
mkdir -p ~/flask-app
cd ~/flask-app

python3 -m venv venv
source venv/bin/activate
```

Installed Flask inside the virtual environment.

```bash
pip install flask
flask --version
```

### 5. Implement Multiple Flask Routes

Created the application file:

```bash
nano app.py
```

The complete application source code is provided below:

```python
from flask import Flask

app = Flask(__name__)


@app.route('/')
def home():
    return "Welcome to the Homepage! This is a basic Flask application."


@app.route('/about')
def about():
    return "About Page: This application demonstrates Flask routes."


@app.route('/contact')
def contact():
    return "Contact Page: For inquiries, contact us at support@example.com."


@app.route('/status')
def status():
    return "Status Page: The application is running smoothly!"


if __name__ == "__main__":
    app.run(host="0.0.0.0", port=80)
```

The `@app.route()` decorator maps each URL path to its corresponding Python function.

Binding the application to `0.0.0.0` allows it to receive requests through the EC2 instance's network interface.

### 6. Verify Port Availability

Checked whether port 80 was already occupied before starting the application.

```bash
sudo ss -tulpn | grep ':80'
```

No output was returned, indicating that no matching listening service was detected.

### 7. Run the Flask Application Using tmux

A tmux session was used to maintain the application process independently of the SSH connection.

```bash
tmux new -s flask-app
```

Inside the tmux session:

```bash
cd ~/flask-app
source venv/bin/activate

sudo venv/bin/python app.py
```

The application started successfully and listened on port 80.

```text
Serving Flask app 'app'
Debug mode: off
Running on all addresses (0.0.0.0)
Running on http://127.0.0.1:80
Running on http://172.31.11.123:80
```

Detached from the tmux session using `Ctrl+B`, followed by `D`.

Verified the session using:

```bash
tmux ls
```

### 8. Test All Application Routes

Accessed each endpoint through the EC2 public IPv4 address using a web browser.

| Route | URL | HTTP Status |
|---|---|---|
| Homepage | http://65.1.112.198/ | 200 OK |
| About | http://65.1.112.198/about | 200 OK |
| Contact | http://65.1.112.198/contact | 200 OK |
| Status | http://65.1.112.198/status | 200 OK |

#### Homepage

```text
Welcome to the Homepage! This is a basic Flask application.
```

#### About Page

```text
About Page: This application demonstrates Flask routes.
```

#### Contact Page

```text
Contact Page: For inquiries, contact us at support@example.com.
```

#### Status Page

```text
Status Page: The application is running smoothly!
```

All four endpoints returned their expected responses successfully.

### 9. Verify Using curl

The following commands can be used to test the endpoints directly from the EC2 instance:

```bash
curl http://localhost/
curl http://localhost/about
curl http://localhost/contact
curl http://localhost/status
```

### 10. Verify Application Logs

The Flask server logs confirmed successful HTTP requests for all four endpoints.

```text
GET / HTTP/1.1          200
GET /about HTTP/1.1     200
GET /contact HTTP/1.1   200
GET /status HTTP/1.1    200
```

## Troubleshooting

### SSH Connection Issue

**Issue:** The initial SSH connection did not complete.

**Resolution:** Reviewed the EC2 security group configuration and corrected the SSH inbound access rule. The connection was established successfully afterward.

### Duplicate tmux Session

**Issue:**

```text
duplicate session: flask-app
```

**Cause:** A tmux session with the same name already existed, and the terminal was already inside that session.

**Resolution:** Verified the current session using:

```bash
echo "$TMUX"
tmux ls
```

Reused the existing session instead of creating another one.

### HTTP 404 for favicon.ico and robots.txt

The browser and automated clients requested additional resources that were not implemented in the Flask application.

These responses did not affect the functionality of the four required application routes.

## Screenshots

| Screenshot | Description |
|---|---|
| [01-ec2-instance.png](screenshots/01-ec2-instance.png) | EC2 instance configuration |
| [02-ssh-connection.png](screenshots/02-ssh-connection.png) | Successful SSH connection |
| [03-python-flask-installation.png](screenshots/03-python-flask-installation.png) | Python and Flask installation |
| [04-flask-application-code.png](screenshots/04-flask-application-code.png) | Complete Flask application code |
| [05-flask-server-running.png](screenshots/05-flask-server-running.png) | Running Flask server and HTTP logs |
| [06-homepage.png](screenshots/06-homepage.png) | Homepage browser output |
| [07-about-page.png](screenshots/07-about-page.png) | About page browser output |
| [08-contact-page.png](screenshots/08-contact-page.png) | Contact page browser output |
| [09-status-page.png](screenshots/09-status-page.png) | Status page browser output |
| [10-tmux-verification.png](screenshots/10-tmux-verification.png) | tmux session verification |

## Key Learnings

- Launching and configuring AWS EC2 instances.
- Troubleshooting SSH connectivity and security group rules.
- Managing Python dependencies using virtual environments.
- Implementing multiple routes using Flask decorators.
- Understanding HTTP requests and response status codes.
- Checking listening ports using Linux networking commands.
- Managing application processes using tmux.
- Testing web applications using browsers and curl.
- Troubleshooting duplicate tmux sessions.
- Recreating application environments after EC2 instance termination.

## Result

Successfully deployed a Flask application on AWS EC2 with four functional routes. All required endpoints were accessible through the public IPv4 address and returned HTTP 200 OK.

## Notes

- The Flask built-in development server was used for this learning assignment. Production deployments should use a production WSGI server and an appropriate reverse proxy.
- The public IPv4 address represents the instance at the time of deployment and may change or become unavailable after stopping or terminating the instance.
- The complete application source code is included in this README for reproducibility.