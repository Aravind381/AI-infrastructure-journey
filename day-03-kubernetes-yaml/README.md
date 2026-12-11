# Day 3 – Kubernetes YAML, ConfigMaps, Secrets and Services

## Objective
Learn to deploy and manage Kubernetes resources using YAML manifests and understand application configuration management.

## Environment
- OS: Windows 11 with WSL2 Ubuntu
- Container runtime: Docker Desktop
- Kubernetes: kind
- Cluster: ai-lab
- Namespace: ai-platform

## Topics Covered
- Kubernetes YAML manifests
- Deployments and ReplicaSets
- Namespaces
- Labels and selectors
- ClusterIP Services
- Kubernetes internal DNS
- ConfigMaps
- Secrets
- Environment variable injection
- Configuration updates and Pod recreation
- Client-side and server-side dry-run validation

## Resources Created

### Deployments
- nginx-yaml-deployment: 2 replicas in default namespace
- nginx-ai-platform: 2 replicas in ai-platform namespace

### Service
- nginx-ai-service
- Type: ClusterIP
- Port: 80
- Selector: app=nginx-ai

### ConfigMap
- Name: ai-app-config
- Namespace: ai-platform
- Contains model name, model version, log level and model endpoint.

### Secret
- Name: ai-app-secret
- Namespace: ai-platform
- Contains lab-only username and password values.
- Secret values are intentionally excluded from this repository.

### Test Pods
- curl-test: Used to test Service connectivity and Kubernetes DNS.
- ai-config-test: Used to verify ConfigMap and Secret environment injection.

## Key Experiments

1. Deployed NGINX using YAML manifests.
2. Created a separate namespace and deployed NGINX inside it.
3. Verified labels and selectors.
4. Exposed the application through a ClusterIP Service.
5. Tested service connectivity using curl.
6. Verified short-name and fully qualified Kubernetes DNS resolution.
7. Injected ConfigMap and Secret values into container environment variables.
8. Updated a ConfigMap and observed that an existing container retained its original environment variable.
9. Recreated the Pod and verified that it received the updated ConfigMap value.
10. Tested invalid YAML using server-side dry-run and restored the valid manifest.

## Important Learnings

- Deployments manage ReplicaSets and Pods.
- Services provide stable networking for changing Pod IP addresses.
- Kubernetes DNS enables service discovery.
- ConfigMaps store non-sensitive application configuration.
- Secrets store sensitive configuration, but require additional security controls.
- Environment variables populated from ConfigMaps and Secrets do not automatically update in running containers.
- Pod recreation is required to load updated environment variables.
- Dry-run validation helps detect configuration problems before applying changes.

## Security Notes

- Used dummy credentials only.
- Did not include Secret values in GitHub documentation.
- Kubernetes Secrets are not automatically encrypted simply because they are stored as Secret resources.
- Production environments should use encryption at rest, restrictive RBAC and an appropriate external secrets-management solution.

## Status
Completed successfully. All application Deployments and test Pods were verified as healthy.
