# Day 2 – Kubernetes Core Concepts

## Objective
Understand Kubernetes Pods, Deployments, ReplicaSets, Services, scaling, self-healing, and service discovery.

## Environment
- Windows 11
- Ubuntu on WSL2
- Docker Desktop
- Kubernetes using kind
- kubectl
- NGINX
- curlimages/curl

## 1. Verify Kubernetes Cluster

```bash
kubectl get nodes
kubectl get pods -n kube-system
kubectl get pods -A
```

Verified that the cluster node and system components were running.

## 2. Create a Standalone Pod

```bash
kubectl run nginx-pod --image=nginx --restart=Never
kubectl get pods
kubectl describe pod nginx-pod
kubectl logs nginx-pod
```

Verified NGINX:

```bash
kubectl exec nginx-pod -- nginx -t
kubectl exec nginx-pod -- curl -I http://localhost
```

Result: HTTP 200 OK.

## 3. Create a Deployment

```bash
kubectl create deployment nginx-deployment --image=nginx
kubectl get deployments
kubectl get replicasets
kubectl describe deployment nginx-deployment
```

Verified the Deployment and ReplicaSet.

## 4. Scale the Deployment

```bash
kubectl scale deployment nginx-deployment --replicas=3
kubectl get pods
kubectl get deployments
```

Result: Three Deployment-managed Pods were running.

## 5. Test Kubernetes Self-Healing

Deleted one Deployment-managed Pod:

```bash
kubectl delete pod POD_NAME
kubectl get pods -w
```

Kubernetes automatically created a replacement Pod.

Verified that the Deployment returned to three available replicas.

## 6. Create a ClusterIP Service

```bash
kubectl expose deployment nginx-deployment \
  --name=nginx-service \
  --port=80 \
  --target-port=80 \
  --type=ClusterIP
```

Verified:

```bash
kubectl get services
kubectl describe service nginx-service
```

The Service selected Pods using the label `app=nginx-deployment`.

## 7. Test Service DNS and Connectivity

```bash
kubectl run curl-test \
  --image=curlimages/curl:latest \
  --restart=Never \
  --command -- curl -I --max-time 10 http://nginx-service
```

Checked the response:

```bash
kubectl logs curl-test
```

Result: HTTP 200 OK.

## 8. Inspect EndpointSlices

```bash
kubectl get endpointslices \
  -l kubernetes.io/service-name=nginx-service
```

Observed three backend Pod IP addresses.

Deleted a Deployment Pod and verified that Kubernetes replaced it and updated the EndpointSlice with the new Pod IP.

## 9. Verify Service After Pod Replacement

Repeated the curl test against `http://nginx-service`.

Result: HTTP 200 OK.

This confirmed that the Service continued routing traffic after Pod replacement.

## 10. Scale Down

```bash
kubectl scale deployment nginx-deployment --replicas=1
kubectl get pods
kubectl get deployments
```

Result: One Deployment-managed replica remained available.

## Key Learnings

- Pods run application containers.
- Deployments manage desired application state.
- ReplicaSets maintain the desired Pod count.
- Services provide stable networking and service discovery.
- Kubernetes automatically replaces deleted Deployment Pods.
- EndpointSlices track Service backend endpoints.
- Kubernetes DNS allows workloads to communicate using Service names.

## Conclusion

Successfully practiced Kubernetes core concepts, scaling, self-healing, ClusterIP networking, DNS resolution, and EndpointSlice updates.

These skills form the foundation for deploying AI workloads and model-serving applications on Kubernetes.
