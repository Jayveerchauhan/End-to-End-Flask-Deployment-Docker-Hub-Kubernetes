#  Flask + Docker + Kubernetes Deployment Guide

This guide walks you through deploying a simple **Flask app** inside a **Docker container**, pushing the image to **Docker Hub**, and running it on **Kubernetes** with multiple replicas and a Service.  
Perfect for beginners! 🎯

---

## 📦 Prerequisites

Make sure you have the following installed:

- [Docker](https://docs.docker.com/get-docker/)  
- [kubectl](https://kubernetes.io/docs/tasks/tools/)  
- [Minikube](https://minikube.sigs.k8s.io/docs/start/) (or any Kubernetes cluster)  
- [Docker Hub account](https://hub.docker.com/)  

---

## 📝 Step 1: Create a Flask App

**`app.py`**

```python
from flask import Flask, jsonify
import os

app = Flask(__name__)

@app.get("/")
def home():
    return jsonify({
        "MESSAGE": os.getenv("MESSAGE", "Hello from Flask + Docker + K8s!"),
        "MONGO_URL": os.getenv("MONGO_URL", "(not set)")
    })

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8000)
```
## Step 2: Write a Dockerfile
```
FROM python:3.12-slim
WORKDIR /app
COPY app.py /app/
RUN pip install --no-cache-dir flask
EXPOSE 8000
CMD ["python", "app.py"]
```
## Step 3: Build the Docker Image
```
docker build -t <your-dockerhub-username>/fenrir:1.0 .
```
## Step 4: Run Locally
```
docker run -d --name fenrir -p 8000:8000 <your-dockerhub-username>/fenrir:1.0

```
Visit 👉 http://127.0.0.1:8000
## Step 5: (Optional) Run MongoDB in Docker
```
docker run -d --name mongo -p 27017:27017 mongo:7
```
Run app container with Mongo URL:
```
docker run -d --name fenrir \
  -p 8000:8000 \
  -e MONGO_URL="mongodb://localhost:27017" \
  <your-dockerhub-username>/fenrir:1.0
```
## Step 6: Push Image to Docker Hub
```
docker login
docker push <your-dockerhub-username>/fenrir:1.0
```
## Step 7: Kubernetes Manifests
- deployment.yaml
```
  apiVersion: apps/v1
kind: Deployment
metadata:
  name: fenrir
spec:
  replicas: 3
  selector:
    matchLabels:
      app: fenrir
  template:
    metadata:
      labels:
        app: fenrir
    spec:
      containers:
        - name: fenrir
          image: <your-dockerhub-username>/fenrir:1.0
          ports:
            - containerPort: 8000
          env:
            - name: MESSAGE
              value: "Hello from K8s"
```
- service.yaml
```
apiVersion: v1
kind: Service
metadata:
  name: fenrir
spec:
  type: ClusterIP
  selector:
    app: fenrir
  ports:
    - port: 8000
      targetPort: 8000
```
## Step 8: Deploy to Kubernetes
```
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl get pods -o wide
kubectl get svc
kubectl rollout status deployment/fenrir
```
## Step 9: Access the App

Option A: Port-forward
```
kubectl port-forward service/fenrir 8000:8000
```
Now open 👉 http://127.0.0.1:8000

Option B: Minikube
```
minikube service fenrir
```
## Step 10: kubectl Cheat Sheet
```
# Show cluster nodes
kubectl get nodes

# Show pods
kubectl get pods

# Show everything
kubectl get all

# Delete a pod (will restart if in Deployment)
kubectl delete pod/<pod-name>

# Delete a Deployment
kubectl delete deployment/<deployment-name>

# Re-apply configs from a folder
kubectl apply -f k8s/
```
## Step 11: Clean Up
```
kubectl delete -f service.yaml -f deployment.yaml
docker rm -f fenrir mongo
docker rmi <your-dockerhub-username>/fenrir:1.0
```

---

Do you want me to also **fill in your actual Docker Hub username (`jayveerchauhan04`)** inside the README so it’s ready to copy-paste and run without edits?




