# Three-Tier Application Deployment on AWS (Using 3 Ubuntu EC2 Instances)

This document explains how to deploy the application using a **classic three-tier architecture** on AWS with three separate Ubuntu EC2 instances.

---

## 🏗️ Architecture

```
Internet User
     ↓
Frontend Server (Nginx + React)
     ↓
Backend Server (Dockerized Node.js API)
     ↓
Database Server (MySQL)
```

Each layer communicates using **Private IP Addresses inside the same VPC**.

---

## ✅ Prerequisites

* 3 Ubuntu 22.04 EC2 instances in the **same VPC**
* SSH access to all instances
* `test.sql` file available for database setup
* Open required ports using Security Groups (see below)

---

## 🔐 Security Group Configuration

| Instance | Port     | Source              |
| -------- | -------- | ------------------- |
| Frontend | 80       | 0.0.0.0/0           |
| Backend  | 3000     | Frontend Private IP |
| Database | 3306     | Backend Private IP  |
| All      | 22 (SSH) | Your IP             |

⚠️ **Do NOT allow 3306 publicly.**

---

# 🗄️ 1️⃣ Database Server Setup (EC2 #3)

## Install MySQL Server

```bash
sudo apt update
sudo apt install mysql-server -y
```

Ensure MySQL is running:

```bash
sudo systemctl start mysql
sudo systemctl enable mysql
sudo systemctl status mysql
```

---

## Login to MySQL

```bash
sudo mysql
```

---

## Create Database

```sql
CREATE DATABASE test;
```

---

## Create Local User (for importing schema)

```sql
CREATE USER 'localuser'@'localhost' IDENTIFIED BY 'LocalPassword';
GRANT ALL PRIVILEGES ON test.* TO 'localuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

---

## Import Schema

Place `test.sql` in the server, then run:

```bash
mysql -u localuser -p test < test.sql
```

---

## Create Remote User for Backend Access

Login again:

```bash
sudo mysql
```

Replace `<BACKEND_PRIVATE_IP>` with actual backend instance private IP.

```sql
CREATE USER 'appuser'@'<BACKEND_PRIVATE_IP>' IDENTIFIED BY 'AppPassword';
GRANT ALL PRIVILEGES ON test.* TO 'appuser'@'<BACKEND_PRIVATE_IP>';
FLUSH PRIVILEGES;
EXIT;
```

---

## Allow Remote Connections to MySQL

Edit MySQL config:

```bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

Find:

```
bind-address = 127.0.0.1
```

Change to:

```
bind-address = 0.0.0.0
```

---

## Restart MySQL

```bash
sudo systemctl restart mysql
```

---

# ⚙️ 2️⃣ Backend Server Setup (EC2 #2)

## Install Docker

```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ubuntu
```

Log out and log back in.

---

## Copy Backend Code to Server

```bash
scp -r backend ubuntu@<BACKEND_PUBLIC_IP>:~
ssh ubuntu@<BACKEND_PUBLIC_IP>
cd backend
```

---

## Configure Environment Variables

Edit `.env`:

```env
DB_HOST=<DATABASE_PRIVATE_IP>
DB_USERNAME=appuser
DB_PASSWORD=AppPassword
DB_NAME=test
APP_PORT=3000
```

---

## Build Docker Image

```bash
docker build -t three-tier-backend .
```

---

## Run Backend Container

```bash
docker run -d \
  --name backend \
  --env-file .env \
  -p 3000:3000 \
  three-tier-backend
```

---

## Verify Backend is Running

```bash
curl http://localhost:3000
```

---

# 🎨 3️⃣ Frontend Server Setup (EC2 #1)

## Install Node.js and NPM

```bash
sudo apt update
sudo apt install nodejs npm -y
```

---

## Copy Client Code

```bash
scp -r client ubuntu@<FRONTEND_PUBLIC_IP>:~
ssh ubuntu@<FRONTEND_PUBLIC_IP>
cd client
```

---

## Install Dependencies

```bash
npm install
npm install mysql2
```

---

## Build Production Files

```bash
npm run build
```

---

## Install Nginx

```bash
sudo apt install nginx -y
```

---

## Remove Default Nginx Page

```bash
sudo rm -rf /var/www/html/*
```

---

## Copy React Build to Nginx Directory

```bash
sudo cp -r build/* /var/www/html/
```

---

## Restart Nginx

```bash
sudo systemctl restart nginx
sudo systemctl enable nginx
```

---

## Access Application

Open browser:

```
http://<FRONTEND_PUBLIC_IP>
```

---

# ⚠️ Important Notes (Common Mistakes)

### ✅ Use PRIVATE IPs Between Tiers

Never connect services using public IPs internally.

---

### ✅ Ensure Instances Are in Same VPC/Subnet

Otherwise backend cannot reach database.

---

### ✅ Backend Security Group Must Allow Only Frontend

This prevents public API exposure.

---

### ✅ Database Must Allow Only Backend IP

Protects database from direct access.

---

### ✅ Docker Container Must Stay Running

Check using:

```bash
docker ps
```

---

# 🎯 Deployment Complete

You now have a fully functional three-tier architecture running on AWS EC2:

✔ Independent scaling layers
✔ Network-level isolation
✔ Containerized backend
✔ Traditional Nginx frontend
✔ Secure MySQL database access

---

**Environment:** AWS EC2 Ubuntu Deployment
**Purpose:** Demo / Learning Three-Tier Architecture
