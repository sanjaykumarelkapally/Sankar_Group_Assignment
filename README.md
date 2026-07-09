# AWS DevOps Intern Assignment — Website Deployment on EC2

A simple static website deployed on an AWS EC2 (Ubuntu) instance using Nginx.

---

## Overview

This assignment demonstrates deploying a basic HTML website on an AWS EC2 instance, covering instance provisioning, Linux server administration, Nginx web server setup, and Git/GitHub version control.

---

## 1. EC2 Instance Setup

1. Logged into the AWS Console → EC2 → **Launch Instance**.
2. Selected **Ubuntu 22.04 LTS**, instance type `t2.micro` (Free Tier).
3. Created a new key pair (`.pem` file) for SSH access and downloaded it.
4. Created a **Security Group** with inbound rules:
   | Type  | Protocol | Port | Source    |
   |-------|----------|------|-----------|
   | SSH   | TCP      | 22   | My IP     |
   | HTTP  | TCP      | 80   | 0.0.0.0/0 |
5. Launched the instance and noted the **Public IPv4 address**.
6. Connected via SSH:
   ```bash
   chmod 400 key.pem
   ssh -i "key.pem" ubuntu@13.60.34.240
   ```

---

## 2. Linux Basics & Nginx Installation

```bash
# To Update system packages
sudo apt update && sudo apt upgrade -y

# To Install Nginx
sudo apt install nginx -y

# To Check Nginx service status
sudo systemctl status nginx

# To Restart Nginx
sudo systemctl restart nginx

# Check disk usage
df -h

# Check memory usage
free -h

# View running processes
top
```

---

## 3. Hosting the Website

1. Replaced the default Nginx page with a custom `index.html` containing Name, College, Branch, Email, and Date:
   ```bash
   sudo nano /var/www/html/index.html
   ```
2. Restarted Nginx to apply changes:
   ```bash
   sudo systemctl restart nginx
   ```
3. Verified the site was live by visiting `http://13.60.34.240:80` in a browser.

---

## 4. Repository Contents

| File          | Description                              |
|---------------|-------------------------------------------|
| `index.html`  | Website hosted on the EC2 instance         |
| `README.md`   | This documentation file                    |
|`Task 1 Deliverables.pdf `| Contains Screenshots of Task 1 |
|`Task 2 Deliverables.pdf `| Contains Screenshots of Task 3 |
|`Task 3 Deliverables.pdf `| Contains Screenshots of Task 3 |
---

## 5. Bonus 

-  Installed Docker and ran `docker run hello-world`

```bash
sudo apt install docker.io -y
sudo docker run hello-world
```

---

## Author

- **Name:** Sanjay kumar Elkapally
- **Email:** elkapallysanjaykumar3@gmail.com
- **College:** CMR Engineering College
- **Branch:** Information Technology
