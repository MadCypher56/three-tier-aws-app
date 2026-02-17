# Three-Tier Application Deployment on AWS (Using 3 Ubuntu EC2 Instances)

This guide walks you through deploying the application in a **classic three-tier architecture** using:

* **EC2 #1 — Frontend (Nginx + React Build)**
* **EC2 #2 — Backend (Dockerized Node.js API)**
* **EC2 #3 — Database (MySQL Server)**

---

## 🏗️ Architecture Overview

```
User → Frontend (Nginx)
           ↓
        Backend (Node.js Docker Container)
           ↓
        Database (MySQL Server)
```

Each tier runs on its own Ubuntu EC2 instance.

---

## ✅ Prerequisites

* 3 Ubuntu 22.04 EC2 Instances
* Security Groups configured (see below)
* Node.js (v18+) installed on Frontend instance
* SSH access to all instances
* `test.sql` file available on DB instance

---

## 🔐 Security Group Configuration (IMPORTANT)

| Tier     | Allow Inbound | Source              |
| -------- | ------------- | ------------------- |
| Frontend | 80 (HTTP)     | 0.0.0.0/0           |
| Backend  | 3000          | Frontend Private IP |
| Database | 3306          | Backend Private IP  |
| SSH      | 22            | Your IP             |

⚠️ Use **Private IPs between tiers**, not public IPs.

---

# 🗄️ 1️⃣ Setup Database Server (EC2 #3)

## Install MySQL

```bash
sudo apt update
sudo apt install mysql-server -y
```

## Secure MySQL

```bash
sudo mysql_secure_installation
```

---

## Create Database

```bash
sudo mysql
```

```sql
CREATE DATABASE test;
EXIT;
```

---

## Create Local User (for schema import)

```bash
sudo mysql
```

```sql
CREATE USER 'localuser'@'localhost' IDENTIFIED BY 'StrongPassword';
GRANT ALL PRIVILEGES ON test.* TO 'localuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

---

## Import Schema

```bash
mysql -u localuser -p test < test.sql
```

---

## Create Remote User (for Backend Access)

Replace `<BACKEND_PRIVATE_IP>`.

```bash
sudo mysql
```

```sql
CREATE USER 'appuser'@'<BACKEND_PRIVATE_IP>' IDENTIFIED BY 'AppPassword';
GRANT ALL PRIVILEGES ON test.* TO 'appuser'@'<BACKEND_PRIVATE_IP>';
FLUSH PRIVILEGES;
EXIT;
```

---

## Allow External Connections

Edit MySQL config:

```bash
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```

Change:

```
bind-address = 127.0.0.1
```

To:

```
bind-address = 0.0.0.0
```

---

## Restart MySQL

```bash
sudo systemctl restart mysql
sudo systemctl status mysql
```

---

# ⚙️ 2️⃣ Setup Backend Server (EC2 #2)

## Install Docker

```bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker ubuntu
```

Logout/Login again.

---

## Clone Project

```bash
git clone <your-repo>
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

## Run Container

```bash
docker run -d \
  --name backend \
  -p 3000:3000 \
  --env-file .env \
  three-tier-backend
```

---

## Verify Backend

```bash
curl http://localhost:3000
```

---

# 🎨 3️⃣ Setup Frontend Server (EC2 #1)

## Install Node.js

```bash
sudo apt update
sudo apt install nodejs npm -y
```

---

## Build React App

```bash
cd client
npm install
npm install mysql2
npm run build
```

---

## Install Nginx

```bash
sudo apt install nginx -y
```

---

## Remove Default Page

```bash
sudo rm -rf /var/www/html/*
```

---

## Copy Build Files

```bash
sudo cp -r build/* /var/www/html/
```

---

## Configure API Endpoint

Edit frontend config (if needed):

Ensure it points to:

```
http://<BACKEND_PRIVATE_IP>:3000
```

---

## Restart Nginx

```bash
sudo systemctl restart nginx
```

---

## Access Application

Open browser:

```
http://<FRONTEND_PUBLIC_IP>
```

---

# ✅ Deployment Complete!

You now have a fully working:

✔ Isolated three-tier architecture
✔ Backend not publicly exposed
✔ Database secured to backend only

