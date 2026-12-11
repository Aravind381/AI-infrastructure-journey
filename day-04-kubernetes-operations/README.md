# Day 4 - Kubernetes Operations

## Objective
Practice Kubernetes operational tasks including deployments, rolling updates,
rollbacks, scaling, resource management, metrics, and troubleshooting.

## Environment
- Kubernetes: kind
- Cluster: ai-lab
- Application: NGINX 1.28
- Namespace: default

## 1. Deployment Operations
- Created an NGINX Deployment with 2 replicas.
- Upgraded the image from nginx:1.27 to nginx:1.28.
- Deployed an invalid image (nginx:99.99) to simulate ImagePullBackOff.
- Inspected Pod events and identified the image pull failure.
- Used rollout undo to restore the previous working version.
- Verified both replicas returned to Running.

## 2. Scaling
- Scaled the Deployment from 2 to 4 replicas.
- Verified all 4 Pods were Running.
- Scaled back to 2 replicas.

## 3. Resource Requests and Limits

Configured the NGINX container with:

| Resource | Request | Limit |
|---|---:|---:|
| CPU | 100m | 500m |
| Memory | 128Mi | 256Mi |

Verified the configuration using kubectl describe deployment.

## 4. Metrics Server
- Installed Metrics Server.
- Diagnosed kubelet TLS certificate SAN validation failure.
- Applied --kubelet-insecure-tls as a local kind lab workaround.
- Verified metrics using kubectl top pods and kubectl top nodes.

Note: The insecure TLS workaround is for this local lab only.
Production clusters should use properly configured and trusted kubelet certificates.

## 5. Troubleshooting

### ImagePullBackOff
Cause: Invalid NGINX image tag (nginx:99.99).
Resolution: Inspected Pod events and rolled back the Deployment.

### Pending Pod
Created memory-test.yaml with a 20Gi memory request.
The scheduler reported:
Insufficient memory.

Deleted the test Pod after confirming the issue.

### Metrics Server TLS
Cause: Kubelet certificate did not contain the node IP in its IP SANs.
Resolution: Used the insecure TLS flag for this local kind environment.

## 6. Key Commands
- kubectl rollout history
- kubectl rollout undo
- kubectl scale
- kubectl set resources
- kubectl describe pod
- kubectl describe deployment
- kubectl top pods
- kubectl top nodes
- kubectl get events

## Outcome
Completed hands-on practice with Kubernetes deployment operations,
scaling, resource configuration, metrics, and troubleshooting.
