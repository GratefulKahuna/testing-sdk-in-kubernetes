# Carbon-Aware Scheduler — Kubernetes Deployment

Local deployment of the [gh-actions-scheduling](https://github.com/SSE-carbon-aware-scheduling/gh-actions-scheduling/tree/scheduler) Flask app on Minikube.

---

## Prerequisites

### 1. Install Minikube

**Windows**

Install Minikube using the guide [here](https://minikube.sigs.k8s.io/docs/start/?arch=%2Fwindows%2Fx86-64%2Fstable%2F.exe+download)


**MacOS**
```bash
brew install minikube
```

### 2. Install kubectl 

**Windows**

Install Kubectl using the guide [here](https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/)

**MacOS**

```bash
brew install kubectl
```
### 3. Open Docker
Make sure to have [Docker](https://www.docker.com/products/docker-desktop/) installed and open before starting the Minikube

### 4. Start Minikube

```bash
minikube start
```

Verify it's running:

```bash
kubectl get nodes
# Should show a node with STATUS = Ready
```

### 4. GitHub Personal Access Token

The repo is private, so you need a PAT to clone it.

1. Go to **GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)**
2. Not sure if it's a must, but check the box for Read/Writer access.
2. Click **Generate new token (classic)**
3. Give it a name, set expiry, and enable the **`repo`** scope
4. Copy the token, you won't see it again

---

## Setup

### 1. Create the Kubernetes secret

```bash
kubectl create secret generic github-token \
  --from-literal=token=ghp_yourTokenHere \
  --from-literal=username=your-github-username
```

Verify it was created:

```bash
kubectl get secrets
```

### 2. Apply the deployment

Then apply deployment:

```bash
kubectl apply -f deployment.yaml
```

---

## Running

### Watch pod startup

```bash
kubectl get pods -w
```

You'll see two stages:
- `Init:Running` — cloning the repo
- `Running` — installing dependencies and starting Flask

This takes a few minutes on first run.

### Open in browser

```bash
minikube service scheduler-service --url
```

This prints a `http://127.0.0.1:XXXXX` URL,  open it in your browser.

---

## Debugging

```bash
# Logs from the git clone step, check whenever pods crash
kubectl logs deployment/scheduler-app -c git-clone

# Logs from the Flask app
kubectl logs deployment/scheduler-app -c runner

# Describe the pod for events (useful if stuck in Init)
kubectl describe pod <pod-name>
```

---

## Cleanup

```bash
# Remove the deployment and service
kubectl delete -f deployment.yaml

# Remove the secret
kubectl delete secret github-token

# Stop Minikube
minikube stop

# Or fully delete the cluster
minikube delete
```


