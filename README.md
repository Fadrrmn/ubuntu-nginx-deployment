# ubuntu-nginx-deployment
Ubuntu Server and Nginx Website Deployment using SSH and SCP.
# Ubuntu Server & Nginx Website Deployment

## Project Overview

This project demonstrates the deployment of a static website on an Ubuntu Server using Nginx as the web server.

The implementation covers server preparation, Nginx installation and configuration, remote server access through SSH, file transfer using SCP, and website testing.

## Technologies & Tools

| Component | Technology |
|---|---|
| Operating System | Ubuntu Server |
| Web Server | Nginx |
| Remote Access | SSH |
| File Transfer | SCP |
| Virtualization | Oracle VirtualBox |
| Web Protocol | HTTP |
| Testing Tools | curl and Web Browser |
| Website | HTML and CSS |

## Project Objectives

- Set up an Ubuntu Server environment.
- Install and configure the Nginx web server.
- Enable remote server administration using SSH.
- Transfer website files from Windows to Ubuntu Server using SCP.
- Deploy a static website.
- Verify website availability using HTTP response codes.

## Implementation Steps

### 1. Nginx Installation

Update the package repository and install Nginx.

```bash
sudo apt update
sudo apt install nginx -y
```

Enable and start the Nginx service.

```bash
sudo systemctl enable --now nginx
```

### 2. Nginx Service Verification

Check whether the Nginx service is running.

```bash
sudo systemctl status nginx
```

Expected result:

```text
Active: active (running)
```

### 3. Website Directory Setup

Create a directory for the website files.

```bash
sudo mkdir -p /var/www/portfolio
```

Create a custom HTML page named `index.html` inside the directory.

### 4. Nginx Configuration

Configure Nginx to serve website files from the portfolio directory.

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name _;

    root /var/www/portfolio;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Enable the website configuration and verify the Nginx configuration.

```bash
sudo ln -s /etc/nginx/sites-available/portfolio /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### 5. SSH Remote Access

Connect to Ubuntu Server remotely from Windows using SSH.

```bash
ssh username@server-ip
```

SSH allows remote administration without directly accessing the server console.

### 6. File Transfer Using SCP

Transfer website files from Windows to Ubuntu Server.

```bash
scp index-test.html username@server-ip:/tmp/
```

Move the transferred file into the website directory.

```bash
sudo cp /tmp/index-test.html /var/www/portfolio/
```

### 7. Website Testing and Validation

Check the HTTP response from the Nginx server.

```bash
curl -I http://localhost
```

Expected response:

```text
HTTP/1.1 200 OK
Server: nginx
```

The website can also be accessed through a web browser using the Ubuntu Server IP address.

```text
http://server-ip
```

## Project Evidence

Screenshots documenting the implementation process:

1. Nginx service status.
2. HTTP 200 response verification.
3. Custom website displayed in a browser.
4. SSH remote connection from Windows.
5. Successful SCP file transfer.
6. Deployed HTML test page.

## Skills Demonstrated

- Linux System Administration
- Ubuntu Server Management
- Nginx Installation and Configuration
- SSH Remote Access
- SCP File Transfer
- Basic Website Deployment
- HTTP Testing and Validation
- Basic Server Troubleshooting

## Project Outcome

Successfully deployed a static website on Ubuntu Server using Nginx.

The project demonstrates basic Linux server administration, remote server management through SSH, file transfer using SCP, and website availability testing.

## Author

**Computer Engineering Student**

Interested in Linux System Administration, DevOps, Cloud Computing, and Cybersecurity.


## Project Screenshots

### 1. Nginx Service Status
![Nginx Status](screenshots/nginx-status.png)

### 2. HTTP 200 Response
![HTTP 200](screenshots/http-200.png)

### 3. Website Deployment
![Website](screenshots/website-browser.png)

### 4. SSH Remote Connection
![SSH Connection](screenshots/ssh-connection.png)

### 5. SCP File Transfer
![SCP Transfer](screenshots/scp-transfer.png)

### 6. Deployed HTML Page
![Deployed Page](screenshots/deployed-page.png)

