# Service Deployment on Minikube

---

## 1. Start Minikube

```bash
# Start Minikube using Docker as the driver
minikube start --driver=docker

# Enable tunnel (required for LoadBalancer services to work)
minikube tunnel
```

---

## 2. Configure Docker to Use Minikube

```bash
# Point Docker CLI to Minikube's internal Docker daemon
# This ensures images are built inside Minikube (no need to push to Docker Hub)
eval $(minikube docker-env)
```

---

## 3. Build Docker Image

```bash
# Build the Docker image inside Minikube
# Replace 'devilGhost/movie:latest' with your desired image name if needed
docker build -t devilGhost/service:latest .
```

---

## 4. Deploy Application

```bash
# Apply Kubernetes service and deployment configuration
kubectl apply -f service.yaml
```

---

## 5. Debugging & Monitoring

```bash
# List all running pods
kubectl get pods

# Describe the deployment (detailed info about replicas, events, etc.)
kubectl describe deployment service-deployment

# Describe the service
kubectl describe service <service>

# Describe a specific pod (replace with actual pod name)
kubectl describe pod <pod-name>
```

---

## 6. Enable Ingress

```bash
# Enable NGINX ingress controller in Minikube
minikube addons enable ingress

# Get Minikube IP (used to access your app)
minikube ip
```

---

## 7. Expose Application via Ingress

```bash
# Check gateway service
kubectl get svc gateway-service

# Apply ingress configuration
kubectl apply -f ingress.yaml
```

---

## 8. Update Hosts File

```bash
# Open hosts file (requires sudo)
sudo nano /etc/hosts
```

Add the following line:

```
# Map Minikube IP to your custom domain
<MINIKUBE_IP>  microbackend.local
```

---

## 🛠️ Useful Commands

```bash
# Get all Kubernetes resources
kubectl get all

# View logs of a pod
kubectl logs <pod-name>

# Delete deployed resources
kubectl delete -f service.yaml
kubectl delete -f ingress.yaml
```

---

## ✅ Notes

* Always run `eval $(minikube docker-env)` in a new terminal before building images.
* Keep `minikube tunnel` running in a separate terminal.
* Use logs (`kubectl logs`) if your pod is not working correctly.

---
