# Day 5 – Kubernetes Networking

## Objective
Understand Kubernetes Services, networking, DNS, and endpoint troubleshooting.

## Topics Covered

### 1. ClusterIP Service
- Exposes applications internally within the cluster.
- Created nginx-service for nginx-network.
- Verified communication from a test Pod.

### 2. EndpointSlices
- Inspected Service backend endpoints.
- Identified Pod IP addresses and ports.
- Learned that EndpointSlices replace the older Endpoints API.

### 3. Kubernetes DNS
- Tested Service DNS resolution.
- Used fully qualified domain names.
- Inspected Pod DNS configuration.
- Explored CoreDNS.

### 4. Cross-Namespace Communication
- Created ai-platform namespace.
- Deployed ai-nginx.
- Accessed its Service from default namespace using DNS.

### 5. NodePort Service
- Created nginx-nodeport.
- Identified assigned NodePort 31214.
- Tested access using kubectl port-forward on localhost:8082.
- Learned about kind networking limitations.

### 6. LoadBalancer Service
- Learned how cloud providers provision external load balancers.
- Compared ClusterIP, NodePort, and LoadBalancer.

### 7. Service Selector Troubleshooting
- Inspected Service selectors and Pod labels.
- Changed selector to an incorrect value.
- Observed empty EndpointSlice endpoints.
- Restored the correct selector.
- Verified traffic recovery without restarting Pods.

## Key Commands

- kubectl get services -A
- kubectl describe service nginx-service
- kubectl get pods --show-labels
- kubectl get endpointslices
- kubectl get pods -o wide
- kubectl exec test-client -- wget -qO- http://nginx-service

## Key Learning

A Kubernetes Service uses label selectors to identify backend Pods.
If selectors don't match, the Service can have no endpoints even
when the Pods are running.

EndpointSlices dynamically track the Service's backend Pods.
