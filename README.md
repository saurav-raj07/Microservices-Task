# Microservices-Task

## Overview
This document provides details on testing various services after running the `docker-compose` file. These services include User, Product, Order, and Gateway Services. Each service has its own endpoints for testing purposes.

---

## Services and Endpoints

### **User Service**
- **Base URL:** `http://localhost:3000`
- **Endpoints:**
  - **List Users:**  
    ```
    curl http://localhost:3000/users
    ```
    Or open in your browser: [http://localhost:3000/users](http://localhost:3000/users)

---

### **Product Service**
- **Base URL:** `http://localhost:3001`
- **Endpoints:**
  - **List Products:**  
    ```
    curl http://localhost:3001/products
    ```
    Or open in your browser: [http://localhost:3001/products](http://localhost:3001/products)

---

### **Order Service**
- **Base URL:** `http://localhost:3002`
- **Endpoints:**
  - **List Orders:**  
    ```
    curl http://localhost:3002/orders
    ```
    Or open in your browser: [http://localhost:3002/orders](http://localhost:3002/orders)

---

### **Gateway Service**
- **Base URL:** `http://localhost:3003/api`
- **Endpoints:**
  - **Users:**  
    ```
    curl http://localhost:3003/api/users
    ```
  - **Products:**  
    ```
    curl http://localhost:3003/api/products
    ```
  - **Orders:**  
    ```
    curl http://localhost:3003/api/orders
    ```

---

## Instructions
1. Start all services using the `docker-compose` file:
   ```
   docker-compose up
   ```
2. Once the services are running, use the above endpoints to verify the functionality.

Happy testing!

## Kubernetes Deployment with Minikube

The Kubernetes manifests are split into two directories:

- `skillsubmission/deployments/` contains the four `Deployment` resources.
- `skillsubmission/services/` contains the four `ClusterIP` `Service` resources.

### Prerequisites

- Docker
- Minikube
- kubectl

### Start Minikube and load the local images

```bash
minikube start

docker build -t microservices-user-service:latest Microservices/user-service
docker build -t microservices-product-service:latest Microservices/product-service
docker build -t microservices-order-service:latest Microservices/order-service
docker build -t microservices-gateway-service:latest Microservices/gateway-service

minikube image load microservices-user-service:latest
minikube image load microservices-product-service:latest
minikube image load microservices-order-service:latest
minikube image load microservices-gateway-service:latest
```

The manifests use `imagePullPolicy: Never` because these images are loaded into
Minikube locally and are not pulled from Docker Hub.

### Deploy all services

```bash
kubectl apply -f skillsubmission/deployments/
kubectl apply -f skillsubmission/services/
kubectl get deployments
kubectl get pods -o wide
kubectl get services
```

Wait until all four pods show `1/1` and `Running`:

```bash
kubectl wait --for=condition=available deployment --all --timeout=120s
```

### Test the gateway

The gateway is intentionally exposed as `ClusterIP`. Use port-forwarding for
local testing:

```bash
kubectl port-forward service/gateway-service 3003:3003
```

In another terminal:

```bash
curl http://localhost:3003/health
curl http://localhost:3003/api/users
curl http://localhost:3003/api/products
curl http://localhost:3003/api/orders
curl -X POST http://localhost:3003/api/orders \
  -H 'Content-Type: application/json' \
  -d '{"userId":1,"productId":2}'
```

The gateway communicates with the backend services through Kubernetes DNS:
`user-service:3000`, `product-service:3001`, and `order-service:3002`.

### Test service discovery from inside the cluster

```bash
kubectl run curl --rm -it --restart=Never \
  --image=curlimages/curl -- \
  curl http://user-service:3000/health
```

Repeat with `product-service:3001/health` and `order-service:3002/health` to
verify each ClusterIP service.

### Logs and troubleshooting

```bash
kubectl logs deployment/gateway-service
kubectl logs deployment/user-service
kubectl describe pod <pod-name>
kubectl get endpoints
kubectl get events --sort-by=.lastTimestamp
```

- `ErrImageNeverPull`: load the exact image names into Minikube with
  `minikube image load`.
- `CrashLoopBackOff`: inspect the relevant deployment logs and confirm the
  container port and `PORT` environment variable.
- Gateway returns a 500: confirm all backend pods are Ready and run
  `kubectl get endpoints user-service product-service order-service`.
- Probes fail: verify each service exposes `/health` on its configured port.

### Required screenshots

For submission evidence, capture screenshots showing:

1. `kubectl get pods` with all pods `1/1 Running`.
2. `kubectl logs deployment/gateway-service` and a successful gateway request.
3. The port-forward terminal and the `curl` results for users, products, and orders.
