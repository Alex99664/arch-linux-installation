---
title: Docker and Docker Compose Project
---

# Docker Project: Deploying Uptime Kuma Using Docker Compose

**Author:** Alex Anagnost  
**Course:** CYB-3353 – System Administration  
**Date:** November 22, 2026

## 1. Introduction

I began the lab by installing Docker and Docker Compose on an Ubuntu Server virtual machine hosted through the University of Tulsa's Proxmox infrastructure. The purpose of this project was to gain experience with containerization and understand how applications can be deployed and managed using Docker Compose.

The application I chose was Uptime Kuma, an open-source monitoring application that allows users to monitor the availability of websites and network services. Uptime Kuma provides a web-based dashboard that displays the current status of monitored services, response times, and connection failures. 

## 2. Environment

I used the following environment to complete the project: 

| Component | Description |
|---|---|
| Operating system | Ubuntu Server |
| Virtualization platform | Proxmox VE |
| Container platform | Docker |
| Container management | Docker Compose |
| Application | Uptime Kuma 2 |
| Text editor | GNU Nano |
| Remote access | SSH |
| Application port | 3001 |

I accessed the university's Proxmox infrastructure through NetBird and used both the Proxmox console and SSH to interact with my Ubuntu Server virtual machine. 

## 3. Docker Installation and Verification

Before deploying Uptime Kuma, I needed Docker and Docker Compose installed on my Ubuntu Server. Docker allows applications to run inside containers without requiring each application to have its own virtual machine.

Docker Compose simplifies this process by allowing an application's configuration, networking, and storage to be defined within a single YAML file.

The following commands can be used to verify the installations: 

```bash
docker --version
docker compose version
```

Once Docker and Docker Compose were available, I began configuring the application. 

## 4. Creating the Project Directory

I created a separate directory within my home directory to store the Uptime Kuma configuration file. 

```bash
mkdir -p ~/uptime-kuma
cd ~/uptime-kuma
```

Keeping the configuration in a separate directory makes the project easier to manage and prevents its files from becoming mixed with unrelated applications.

I then created the Docker Compose configuration file using Nano. 

```bash
nano docker-compose.yml
```

## 5. Docker Compose Configuration

The following is the configuration I used to deploy Uptime Kuma: 

```yaml
services:
  uptime-kuma:
    image: louislam/uptime-kuma:2
    container_name: uptime-kuma
    restart: unless-stopped
    ports:
      - "127.0.0.1:3001:3001"
    volumes:
      - uptime-kuma-data:/app/data

volumes:
  uptime-kuma-data:
```

### Configuration explanation

| Configuration | Purpose |
|---|---|
| `services` | Defines the applications managed by Docker Compose. |
| `uptime-kuma` | Identifies the application service. |
| `image` | Specifies the Uptime Kuma version 2 image from Docker Hub. |
| `container_name` | Assigns a recognizable name to the container. |
| `restart: unless-stopped` | Allows the container to restart automatically unless manually stopped. |
| `ports` | Maps port 3001 inside the container to port 3001 on the VM's loopback interface. |
| `volumes` | Provides persistent storage for application data. |
| `/app/data` | The directory inside the container where Uptime Kuma stores its data. |

I configured the application to bind to 127.0.0.1 rather than exposing it directly through the virtual machine's network interface. This allowed me to access the application through an SSH tunnel without making the dashboard directly accessible to other devices on the network.

The persistent Docker volume ensures that account information, monitoring configurations, and application data remain available when the container is restarted or recreated using the same volume.

**Screenshot 1: Docker Compose Configuration**

![Docker Compose configuration](<Docker Compose configuration.png>) 

## 6. Troubleshooting Configuration Errors

During the initial configuration process, I encountered several errors related to the formatting of the YAML file.

The first error I received was: 

```text
yaml: line 2: mapping values are not allowed in this context
```

This occurred because the configuration file was not properly formatted. YAML relies on indentation to determine the relationship between different configuration settings.

After attempting to correct the formatting, I encountered another error: 

```text
services.image must be a mapping
```

The image property was not properly nested underneath the Uptime Kuma service. I corrected the indentation so that each property belonged to the appropriate section.

I also encountered an error caused by capitalizing the volumes property. Docker Compose did not recognize Volumes as a valid configuration property.

I used the following command to correct the capitalization: 

```bash
sed -i 's/Volumes:/volumes:/g' docker-compose.yml
```

I then validated the configuration using:

```bash
sudo docker compose config
```

Once the configuration was successfully validated, I proceeded with deploying the application. 

## 7. Troubleshooting Network and DNS Issues

After correcting the configuration file, I attempted to start the container using:

```bash
sudo docker compose up -d
```

However, Docker was unable to download the Uptime Kuma image because it encountered a DNS timeout while attempting to communicate with Docker Hub.

The error indicated that the system could not resolve the following hostname: registry-1.docker.io

To investigate the problem, I tested the virtual machine's network connectivity using the following commands: 

```bash
ping -c 4 8.8.8.8
ping -c 4 google.com
resolvectl status
ip -br a
ip route
```

Although the ping to 8.8.8.8 failed, the virtual machine successfully communicated with Google. This indicated that the virtual machine had internet connectivity despite the earlier DNS timeout.

I restarted the system's DNS resolver and cleared its cache using: 

```bash
sudo systemctl restart systemd-resolved
sudo resolvectl flush-caches
```

I then tested whether the Docker registry hostname could be resolved: 

```bash
resolvectl query registry-1.docker.io
```

To further verify connectivity, I used: 

```bash
curl -I --max-time 15 https://registry-1.docker.io/v2/
```

The registry returned an HTTP 401 Unauthorized response. Although this was an authentication response, it confirmed that the virtual machine could successfully communicate with the Docker registry.

Following these troubleshooting steps, I was able to download the Uptime Kuma image successfully. The exact underlying cause of the original DNS timeout was not conclusively determined. 

## 8. Deploying Uptime Kuma

After restoring connectivity to Docker Hub, I downloaded the application image using:

```bash
sudo docker compose pull
```

Docker successfully downloaded the layers required to run Uptime Kuma.

I then started the application:

```bash
sudo docker compose up -d
```

The -d option runs the container in detached mode, allowing the application to continue running in the background.

Docker Compose successfully created the application's network, persistent storage volume, and container.

To verify that the application was running, I entered:

```bash
sudo docker compose ps
```

The output displayed the Uptime Kuma container with a healthy status, confirming that the application had been successfully deployed.

**Screenshot 2: Container Deployment**

![Container deployment](<container demployment.png>) 

## 9. Accessing Uptime Kuma Through SSH

Since the application was configured to use the virtual machine's loopback address, I could not access the dashboard directly using the virtual machine's IP address.

To resolve this, I established an SSH tunnel through Windows PowerShell using the following command: 

```powershell
ssh -L 3001:127.0.0.1:3001 <username>@<vm-ip>
```

This command forwards port 3001 on my local computer to port 3001 on the Ubuntu Server virtual machine through an encrypted SSH connection.

After establishing the connection, I opened my web browser and navigated to: [http://localhost:3001](http://localhost:3001/)

I was presented with the Uptime Kuma account setup page, where I created an administrator account.

One issue I encountered was that the dashboard became inaccessible when the SSH connection was interrupted. However, the Docker container continued running independently of the SSH connection. Reestablishing the SSH tunnel allowed me to access the dashboard again without losing my application data. 

## 10. Configuring a Website Monitor

To demonstrate that Uptime Kuma was functioning correctly, I created a monitor for Google's website.

I used the following configuration: 

| Setting | Value |
|---|---|
| Monitor type | HTTP(s) |
| Friendly name | Google |
| Website URL | https://www.google.com |
| Heartbeat interval | 60 seconds |

After saving the configuration, Uptime Kuma began sending requests to Google's website to determine whether it was available.

The dashboard displayed the following results:

- Active monitors: 1
- Down monitors: 0
- Monitor status: Up
- HTTP response: 200 OK

The successful HTTP response confirmed that Uptime Kuma was functioning as intended and could communicate with external websites from within the Docker container.

**Screenshot 3: Uptime Kuma Dashboard**

![Uptime Kuma dashboard](<uptime-dashboard.png>) 

## 11. Managing the Docker Container

One of the benefits of Docker Compose is that the application can be managed using a small number of commands.

The following commands can be used to manage the Uptime Kuma deployment: 

| Command | Purpose |
|---|---|
| `sudo docker compose up -d` | Starts the application in the background. |
| `sudo docker compose ps` | Displays the container's current status. |
| `sudo docker compose logs` | Displays application logs. |
| `sudo docker compose stop` | Stops the running container. |
| `sudo docker compose restart` | Restarts the container. |
| `sudo docker compose down` | Removes the container and its associated network without removing the named volume by default. |
| `sudo docker compose pull` | Downloads the configured application image. |

These commands allow the application to be maintained without having to manually recreate its configuration each time it is started. 

## 12. Conclusion

Through this project, I gained experience deploying and managing an application using Docker and Docker Compose. Unlike manually installing an application and its dependencies directly onto an operating system, Docker allowed me to deploy Uptime Kuma using a relatively small configuration file.

The most challenging aspects of the project were troubleshooting the YAML formatting errors and resolving the DNS connectivity issue that initially prevented Docker from downloading the application image. Working through these problems helped me better understand how configuration files, network connectivity, and container deployment are related.

By the end of the project, I successfully deployed Uptime Kuma, configured persistent storage, accessed the application through SSH port forwarding, and created a functioning website monitor. The application returned a successful HTTP response and the Docker container reported a healthy status, demonstrating that the deployment was successful.
