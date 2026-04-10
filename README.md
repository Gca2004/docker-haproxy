# docker-haproxy
🚀 Full-stack app with React, FastAPI and HAProxy as load balancer. Containerized with Docker Compose, deployed on Minikube (Kubernetes) and load tested with Apache JMeter. Includes Dockerfiles, HAProxy config and Kubernetes manifests.

# 🚀 React + FastAPI + HAProxy — Load Balancing & Containerization

Full-stack application containerized with Docker, featuring HAProxy as a load balancer in front of a FastAPI backend and a React/Vite frontend. Includes Docker Compose setup for local deployment, Kubernetes manifests for Minikube, and Apache JMeter load testing.

---

## 🏗️ Project Structure

```
.
├── backend/
│   ├── main.py
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── Dockerfile
├── haproxy/
│   └── haproxy.cfg
├── docker-compose.yml
└── README.md
```

---

## ⚙️ Tech Stack

- **Frontend:** React + Vite, served with Nginx
- **Backend:** Python + FastAPI + Uvicorn
- **Load Balancer:** HAProxy
- **Containerization:** Docker + Docker Compose
- **Orchestration:** Kubernetes (Minikube)
- **Load Testing:** Apache JMeter

---

## 🐳 Step 1 — Run with Docker Compose

### Requirements
- Docker Desktop installed and running

### Steps

1. Clone the repository and go to the project folder:
```bash
cd docker-haproxy
```

2. Build and start all services:
```bash
docker compose up --build
```

3. Open the app in your browser:
```
http://localhost:3000
```

4. Test the API through HAProxy:
```bash
curl http://localhost/api/hello
```

Expected response:
```json
{"message": "Hello from FastAPI!"}
```

5. Check HAProxy stats:
```
http://localhost/stats
```

---

## ⚖️ How HAProxy Works

HAProxy listens on port 80 and routes traffic based on URL rules:

- Requests to `/api/` → forwarded to the **FastAPI backend**
- Requests to `/stats` → shows the **HAProxy stats dashboard**
- All other requests → served by the **React frontend**

It uses a `roundrobin` strategy to distribute load evenly across backend instances.

```
Client → HAProxy (port 80) → /api/*  → Backend (FastAPI)
                           → /stats  → Stats page
                           → /*      → Frontend (React + Nginx)
```

---

## ☸️ Step 2 — Deploy on Minikube

### Requirements
- Minikube installed
- kubectl installed

### Steps

1. Start Minikube:
```bash
minikube start
```

2. Apply the Kubernetes manifests:
```bash
kubectl apply -f k8s/
```

3. Check that all pods are running:
```bash
kubectl get pods
```

Expected output:
```
NAME                        READY   STATUS    RESTARTS   AGE
backend-69c76f8cd4-xxxxx    1/1     Running   0          1m
backend-69c76f8cd4-xxxxx    1/1     Running   0          1m
frontend-568c96bbb8-xxxxx   1/1     Running   0          1m
```

4. Get the frontend URL:
```bash
minikube service frontend --url
```

5. Open the URL in your browser or test with curl:
```bash
curl http://127.0.0.1:<PORT>
```

> **Note:** On Windows with Docker driver, keep the terminal open where you ran `minikube service frontend --url`. Closing it will stop the tunnel.

---

## 🧪 Step 3 — Load Testing with JMeter

### Requirements
- Apache JMeter installed

### Setup

1. Open JMeter and create a **Thread Group**
2. Add an **HTTP Request** sampler:
   - Server: `localhost` (Docker) or `127.0.0.1` (Minikube)
   - Port: `80` (Docker) or the port given by Minikube
   - Path: `/api/hello`
3. Add the following listeners:
   - **View Results Tree** — shows each request result
   - **Summary Report** — shows throughput and error rate
   - **Response Time Graph** — shows response time over time

### Run the test

Press the **Play** button and check the results in each listener.

---

## 📊 JMeter Results Explained

| Metric | Description |
|---|---|
| **Throughput** | Requests per second the server can handle |
| **Latency** | Time until the first byte is received |
| **Error %** | Percentage of failed requests |
| **Response Time** | Total time to complete a request |

---

## 📝 Notes

- The `haproxy.cfg` file must end with a blank line or HAProxy will fail to start.
- The frontend and backend communicate through the internal Docker network — only HAProxy needs to expose port 80.
- In Minikube, the backend is exposed as `ClusterIP` (internal only) and the frontend as `NodePort` (externally accessible).
