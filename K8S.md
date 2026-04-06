# ☸️ Kubernetes Complete Guide (Kind + kubectl)

This guide covers everything from **cluster setup → deployments → advanced operations**.

---

# Prerequisites

* Linux / Mac / WSL
* Installed:

  * `kubectl`
  * `kind`
  * `docker` OR `podman`

Check versions:

```bash
kubectl version --client
kind version
```

---

# 1. Create Cluster (Kind)

## Create cluster

```bash
kind create cluster
```

## With Docker explicitly

```bash
kind create cluster --name my-cluster
```

## With Podman

```bash
KIND_EXPERIMENTAL_PROVIDER=podman kind create cluster
```

## List clusters

```bash
kind get clusters
```

## Delete cluster

```bash
kind delete cluster
```

---

# 2. Verify Cluster

```bash
kubectl get nodes
kubectl cluster-info
kubectl config get-contexts
kubectl config current-context
```

---

# 3. Basic kubectl Commands

## Get resources

```bash
kubectl get pods
kubectl get nodes
kubectl get deployments
kubectl get services
```

## Detailed info

```bash
kubectl describe pod <pod-name>
kubectl describe node <node-name>
```

## Logs

```bash
kubectl logs <pod-name>
```

---

# 4. Create Deployment

```bash
kubectl create deployment web --image=nginx
```

## Check

```bash
kubectl get deployments
kubectl get pods
```

---

# 5. Scaling

```bash
kubectl scale deployment web --replicas=3
```

---

# 6. Update Deployment

```bash
kubectl set image deployment/web nginx=nginx:latest
```

## Rollout status

```bash
kubectl rollout status deployment/web
```

## Rollback

```bash
kubectl rollout undo deployment/web
```

---

# 7. Expose Service

```bash
kubectl expose deployment web --type=NodePort --port=80
```

## Get service

```bash
kubectl get svc
```

---

# 8. Port Forwarding

```bash
kubectl port-forward service/web 8080:80
```

Open:

```
http://localhost:8080
```

---

# 9. YAML-Based Deployment

## Create file: deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx
          ports:
            - containerPort: 80
```

## Apply

```bash
kubectl apply -f deployment.yaml
```

## Delete

```bash
kubectl delete -f deployment.yaml
```

---

# 10. Service YAML

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

Apply:

```bash
kubectl apply -f service.yaml
```

---

# 11. Namespaces

```bash
kubectl create namespace dev
kubectl get namespaces
kubectl config set-context --current --namespace=dev
```

---

# 12. Advanced Debugging

## Get all resources

```bash
kubectl get all
```

## Watch changes

```bash
kubectl get pods -w
```

## Exec into container

```bash
kubectl exec -it <pod-name> -- /bin/bash
```

---

# 13. ConfigMaps

```bash
kubectl create configmap app-config --from-literal=env=prod
kubectl get configmaps
```

---

# 14. Secrets

```bash
kubectl create secret generic app-secret --from-literal=password=1234
kubectl get secrets
```

---

# 15. Multi-Service Architecture (Example)

For microservices:

| Service            | Port |
| ------------------ | ---- |
| API Gateway        | 3000 |
| Auth Service       | 3001 |
| Payment Service    | 3002 |
| Evaluation Service | 3003 |

Each will have:

* Deployment
* Service

---

# 16. Ingress (Routing)

Install ingress (kind):

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```

Example ingress:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
spec:
  rules:
    - http:
        paths:
          - path: /auth
            pathType: Prefix
            backend:
              service:
                name: auth-service
                port:
                  number: 3001
```

---

# 17. Cleanup

```bash
kubectl delete deployment web
kubectl delete service web
kind delete cluster
```

---

# Key Concepts Summary

| Concept    | Meaning        |
| ---------- | -------------- |
| Cluster    | Infrastructure |
| Pod        | Smallest unit  |
| Deployment | Manages pods   |
| Service    | Networking     |
| Namespace  | Isolation      |

---

# Pro Tips

* Always use YAML in real projects
* Use `kubectl get all` to debug fast
* Learn logs + describe → most powerful combo

---

# One-line Summary
 Kubernetes = **Run, scale, and manage containers automatically**
---
