# Kubernetes Deployment

This directory contains the Kubernetes manifests for the four microservices:

- `deployments/` - Kubernetes Deployment resources
- `services/` - Kubernetes ClusterIP Service resources

## Application components

| Component | Container port | Kubernetes service |
| --- | ---: | --- |
| User Service | 3000 | `user-service` |
| Product Service | 3001 | `product-service` |
| Order Service | 3002 | `order-service` |
| Gateway Service | 3003 | `gateway-service` |

The gateway communicates with the backend services using Kubernetes DNS names:

```text
http://user-service:3000
http://product-service:3001
http://order-service:3002
```

## Prerequisites

Install and start:

- Docker
- Minikube
- kubectl

Check the installations:

```bash
docker --version
minikube version
kubectl version --client
```

## Start Minikube

```bash
minikube start --driver=docker
kubectl config use-context minikube
kubectl get nodes
```

The node should report `Ready`.

## Build the local images

Build the images from the repository root:

```bash
docker build -t microservices-user-service:latest Microservices/user-service
docker build -t microservices-product-service:latest Microservices/product-service
docker build -t microservices-order-service:latest Microservices/order-service
docker build -t microservices-gateway-service:latest Microservices/gateway-service
```

Load the images into Minikube:

```bash
minikube image load microservices-user-service:latest
minikube image load microservices-product-service:latest
minikube image load microservices-order-service:latest
minikube image load microservices-gateway-service:latest
```

The Deployment manifests use `imagePullPolicy: Never`, so Kubernetes uses the
images loaded into Minikube instead of trying to pull them from Docker Hub.

## Deploy the application

Apply Deployments and Services separately:

```bash
kubectl apply -f skillsubmission/deployments/
kubectl apply -f skillsubmission/services/
```

Check the created resources:

```bash
kubectl get deployments
kubectl get pods -o wide
kubectl get services
kubectl get endpoints
```

Wait for all deployments to become available:

```bash
kubectl wait --for=condition=available deployment --all --timeout=120s
```

Expected result: all four pods should show `1/1 Running`.

## Health checks

Every service exposes a `/health` endpoint. Kubernetes uses these endpoints for
liveness and readiness probes.

```bash
kubectl get pods
kubectl describe pod <pod-name>
```

The pod should remain Ready after the probes pass.

## Test through the gateway

Because the services use `ClusterIP`, port-forward the gateway for local access:

```bash
kubectl port-forward service/gateway-service 3003:3003
```

Keep that command running and use another terminal:

```bash
curl http://localhost:3003/health
curl http://localhost:3003/api/users
curl http://localhost:3003/api/products
curl http://localhost:3003/api/orders
```

Create an order through the gateway:

```bash
curl -X POST http://localhost:3003/api/orders \
  -H 'Content-Type: application/json' \
  -d '{"userId":1,"productId":2}'
```

## Test internal service discovery

Run a temporary curl pod inside the Kubernetes cluster:

```bash
kubectl run curl --rm -it --restart=Never \
  --image=curlimages/curl -- \
  curl http://user-service:3000/health
```

Repeat the test for the other services:

```bash
kubectl run curl --rm -it --restart=Never \
  --image=curlimages/curl -- \
  curl http://product-service:3001/health

kubectl run curl --rm -it --restart=Never \
  --image=curlimages/curl -- \
  curl http://order-service:3002/health
```

These tests verify ClusterIP service discovery and backend connectivity.

## Logs and troubleshooting

View application logs:

```bash
kubectl logs deployment/user-service
kubectl logs deployment/product-service
kubectl logs deployment/order-service
kubectl logs deployment/gateway-service
```

Inspect a failing pod and recent cluster events:

```bash
kubectl describe pod <pod-name>
kubectl get events --sort-by=.lastTimestamp
```

Common issues:

- `ErrImageNeverPull`: load the exact image names into Minikube again with
  `minikube image load`.
- `ImagePullBackOff`: verify that the image tag matches the Deployment and that
  the image was loaded into the active Minikube profile.
- `CrashLoopBackOff`: inspect the container logs and confirm the configured
  `PORT` environment variable.
- Gateway returns a 500 response: check that all backend pods are Ready and
  that `kubectl get endpoints` lists endpoints for all three backend Services.
- Readiness probe failure: confirm the service exposes `/health` on its expected
  port.
- Services have no endpoints: confirm the Service selector matches the pod
  label, such as `app: user-service`.

## Rebuild after code changes

After changing application code, rebuild and reload the affected image, then
restart its Deployment:

```bash
docker build -t microservices-gateway-service:latest Microservices/gateway-service
minikube image load microservices-gateway-service:latest
kubectl rollout restart deployment/gateway-service
kubectl rollout status deployment/gateway-service
```

Use the equivalent service name for the other components.

## Stop and clean up

Remove the application resources:

```bash
kubectl delete -f skillsubmission/services/
kubectl delete -f skillsubmission/deployments/
```

Stop Minikube:

```bash
minikube stop
```

## Suggested submission screenshots

Capture the following evidence for the Kubernetes submission:

1. `kubectl get pods` showing all four pods as `1/1 Running`.
2. `kubectl get services` showing all four ClusterIP Services.
3. Gateway and backend logs showing successful startup and communication.
4. Port-forwarded curl results for health, users, products, and orders.
