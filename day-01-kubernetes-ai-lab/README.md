# Day 1 – Kubernetes Environment Setup and First Deployment

## Objective
Set up a local Kubernetes learning environment using WSL2, Docker Desktop, kind, and kubectl.

## Environment
- OS: Windows 11
- Linux: Ubuntu on WSL2
- Container runtime: Docker Desktop
- Kubernetes cluster: kind
- Kubernetes CLI: kubectl
- Application: NGINX

## 1. Verify Linux Environment

```bash
uname -a
whoami
```

Verified Ubuntu running under WSL2.

## 2. Verify Docker

```bash
docker --version
docker run hello-world
```

Verified Docker installation and container execution.

## 3. Verify Kubernetes Tools

```bash
kubectl version --client
kind version
```

## 4. Create Kubernetes Cluster

```bash
kind create cluster --name ai-lab
kubectl get nodes
kubectl get pods -n kube-system
```

Verified the Kubernetes control plane and system Pods.

## 5. Deploy NGINX

```bash
kubectl create deployment nginx --image=nginx
kubectl get deployments
kubectl get pods
```

Verified that the NGINX Pod reached Running status.

## 6. Expose NGINX Using a Service

```bash
kubectl expose deployment nginx --port=80 --type=ClusterIP
kubectl get services
```

## 7. Access NGINX Locally

```bash
kubectl port-forward service/nginx 8081:80
```

Opened the following address in a browser:

http://localhost:8081

Verified the NGINX welcome page.

Note: Port 8081 was used because Jenkins was already using port 8080.

## 8. Key Learnings

- Installed and configured Docker Desktop with WSL2.
- Learned basic Kubernetes cluster management using kind.
- Used kubectl to inspect Kubernetes resources.
- Created a Kubernetes Deployment.
- Exposed an application through a ClusterIP Service.
- Accessed the application through port forwarding.

## Conclusion

Successfully built a local Kubernetes learning environment and deployed my first NGINX application.

This environment will be used for upcoming Kubernetes and AI infrastructure labs.
