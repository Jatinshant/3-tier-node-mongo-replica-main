# 🚀 DevOps Project: Production-Grade 3-Tier Node.js + MongoDB Replica Set with NGINX & Monitoring Stack

## 👨‍💻 Author

**Jatin Shant**
DevOps Engineer | AWS | Docker | Kubernetes | CI/CD | Monitoring Enthusiast

---

# 📌 Project Overview

This project demonstrates a **production-grade 3-tier DevOps infrastructure** deployed using **Docker Compose** on Ubuntu.

The setup includes:

* Node.js + Express Authentication API
* MongoDB 3-Node Replica Set
* NGINX Reverse Proxy with SSL
* Prometheus Monitoring Stack
* Grafana Visualization Dashboard
* Docker-based Containerized Infrastructure

The entire environment is fully containerized, isolated through private Docker networking, and designed following production-level DevOps practices.

---

# 🏗️ Architecture Overview

```text id="f7oq88"
Internet Traffic
       ↓
NGINX Reverse Proxy (SSL)
       ↓
Node.js + Express Application
       ↓
MongoDB Replica Set (3 Nodes)
       ↓
Monitoring Stack
(Prometheus + Grafana + Exporters)
```

---

# ⚙️ Tech Stack

| Layer             | Technology                       |
| ----------------- | -------------------------------- |
| Operating System  | Ubuntu 22.04                     |
| Containerization  | Docker & Docker Compose          |
| Backend           | Node.js & Express.js             |
| Database          | MongoDB Replica Set              |
| Reverse Proxy     | NGINX                            |
| Monitoring        | Prometheus                       |
| Visualization     | Grafana                          |
| Metrics Exporters | Node Exporter & MongoDB Exporter |
| Security          | SSL/TLS                          |

---

# 🐳 Infrastructure Components

## 🔹 NGINX Reverse Proxy

* SSL Termination
* HTTPS Enforcement
* Reverse Proxy Routing
* TLSv1.2 / TLSv1.3 Security

## 🔹 Node.js Authentication API

* User Registration/Login
* bcrypt Password Hashing
* MongoDB Integration
* REST API Architecture

## 🔹 MongoDB Replica Set

* 3 MongoDB Nodes
* Replica Set Failover
* KeyFile Authentication
* High Availability Architecture

## 🔹 Monitoring Stack

* Prometheus Metrics Collection
* Grafana Dashboard Visualization
* MongoDB Exporter
* Node Exporter

---

# 📂 Project Structure

```text id="o7ckig"
mongo-task/
├── docker-compose.yml
├── mongo/
├── nodeapp/
├── nginx/
├── monitoring/
├── data/
└── assets/
```

---

# 🔄 Deployment Workflow

## Step 1 — Clone Repository

```bash id="8l4d0k"
git clone <repository-url>
cd project-folder
```

## Step 2 — Generate MongoDB Keyfile

```bash id="wbrynd"
openssl rand -base64 756 > mongo/keyfile
chmod 400 mongo/keyfile
```

## Step 3 — Configure SSL Certificates

```bash id="jlwmh9"
mkdir -p nginx/ssl
```

## Step 4 — Start Full Infrastructure

```bash id="ng5vsv"
docker compose up -d
```

## Step 5 — Initialize MongoDB Replica Set

```bash id="4xnbqp"
docker exec -it mongo1 mongosh
```

---

# 🌐 Service Endpoints

| Service           | URL                     |
| ----------------- | ----------------------- |
| Application       | https://your-domain.com |
| Grafana Dashboard | http://localhost:3001   |
| Prometheus        | http://localhost:9090   |
| Node Exporter     | http://localhost:9100   |
| Mongo Exporter    | http://localhost:9216   |

---

# 📊 Monitoring & Observability

This setup includes complete infrastructure monitoring:

## Prometheus

* Metrics scraping every 5 seconds
* Infrastructure monitoring
* Application metrics collection

## Grafana

* Pre-configured dashboards
* Real-time visualization
* System health tracking

## Exporters

* Node Exporter for host metrics
* MongoDB Exporter for database metrics

---

# 🔐 Security Features

✅ SSL/TLS Encryption
✅ MongoDB Replica Set Authentication
✅ Private Docker Networking
✅ bcrypt Password Hashing
✅ HTTPS Redirection
✅ TLSv1.2 & TLSv1.3 Enforcement

---

# 🚀 Key Features

* Production-grade Infrastructure
* High Availability MongoDB Setup
* Secure Reverse Proxy Architecture
* Full Monitoring Stack
* Dockerized Deployment
* Container Isolation
* Automated Service Management

---

# 📚 Key Learnings

* MongoDB Replica Set Configuration
* Docker Compose Orchestration
* NGINX Reverse Proxy Setup
* SSL/TLS Configuration
* Prometheus & Grafana Monitoring
* Node.js Authentication Architecture
* Production-grade DevOps Practices

---

# 🧑‍💻 About Me

Hi, I'm **Jatin Shant**, a DevOps Engineer passionate about:

* AWS Cloud Infrastructure
* Docker & Kubernetes
* CI/CD Automation
* Monitoring & Observability
* Linux Administration
* Infrastructure Automation

---

# 📌 Topics

`DevOps` `Docker` `Docker Compose` `NodeJS` `MongoDB` `Replica Set` `NGINX` `Prometheus` `Grafana` `Monitoring` `SSL` `TLS` `Containerization` `AWS` `Linux`
