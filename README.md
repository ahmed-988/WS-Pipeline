# 🚀 CI/CD Pipeline Automation using Jenkins, Docker, Kubernetes

## Overview

This project demonstrates an end-to-end CI/CD pipeline for building, containerizing, testing, and deploying a Java Web Application using GitHub, Jenkins, Maven, Docker, and Kubernetes.

## 🔄 Project Workflow

```text
                    👨‍💻 Source Code
                         │
                         ▼
                    🐙 GitHub
                         │
                         ▼
                    🔧 Jenkins
                         │
              ┌──────────┴──────────┐
              ▼                     ▼
        📦 Maven Build        🐳 Docker Build
              │                     │
              ▼                     ▼
          WAR File             Docker Image
                                    │
                                    ▼
                              🧪 Container Test
                                    │
                                    ▼
                              🗑️ Remove Container
                                    │
                                    ▼
                             ☸️ Kubernetes
                                    │
              ┌─────────────┬───────┴────────┐
              ▼             ▼                ▼
          🚀 App          🐬 MySQL       🐇 RabbitMQ
              │
              ▼
         ⚡ Memcached
```


## 🐙 GitHub

Used GitHub for **Source Code Management**.

```text
📦 Project
├── 🐳 Dockerfile
├── 🔧 Jenkinsfile
├── 📦 pom.xml
├── ☸️ kubernetes/
├── 💻 src/
└── 📖 README.md
```

---

## 🐳 Docker

Created a `Dockerfile` to containerize the Java application.

* 🐱 Tomcat 8 + JRE 11
* 📦 Copy WAR file into Tomcat
* 🌐 Expose port `8080`
* ▶️ Start Tomcat

---

## 🔧 Jenkins CI/CD

Created a **Declarative Pipeline** with:

```text
1️⃣ Maven Build
      ↓
2️⃣ Docker Image Build
      ↓
3️⃣ Docker Container Test
      ↓
4️⃣ Remove Test Container
      ↓
5️⃣ Kubernetes Deployment
```

Maven:

```bash
mvn clean install -DskipTests
```

Docker:

```bash
docker build -t app_from_jenkins:v$BUILD_NUMBER .
```

Kubernetes:

```bash
cd kubernetes
minikube kubectl -- apply -f .
```

---

## ☸️ Kubernetes

Created Kubernetes manifests for:

### 🚀 Deployments

* Application — **3 Replicas**
* MySQL — 1 Replica
* RabbitMQ — 1 Replica
* Memcached — 1 Replica

### 🌐 Services

* Application — `LoadBalancer`
* MySQL — `ClusterIP`
* RabbitMQ — `ClusterIP`
* Memcached — `ClusterIP`

### 🔐 Secret

Used Kubernetes Secret for:

* Database Password
* RabbitMQ Password

---

## 📊 Final Result

```text
☸️ Kubernetes Cluster
│
├── 🚀 Java App → 3 Pods
├── 🐬 MySQL → 1 Pod
├── 🐇 RabbitMQ → 1 Pod
└── ⚡ Memcached → 1 Pod
```

✅ CI/CD Pipeline Successfully Executed
✅ Docker Image Built & Tested
✅ Kubernetes Deployment Successful
✅ Application Running with **3/3 Replicas**

---

## 🛠️ Technologies

`GitHub` • `Jenkins` • `Maven` • `Docker` • `Kubernetes` • `Minikube` • `Tomcat` • `MySQL` • `RabbitMQ` • `Memcached`

---

## 👨‍💻 Author

**Ahmed Anany**

DevOps | Networking | Cloud
