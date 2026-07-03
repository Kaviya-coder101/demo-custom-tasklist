# Local Development Setup

## Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| Java | 21+ | `brew install openjdk@21` |
| Node | 20+ | `brew install node` |
| Docker | latest | [docker.com](https://www.docker.com/products/docker-desktop) |
| Kind | latest | `brew install kind` |
| Helm | 3+ | `brew install helm` |
| kubectl | latest | `brew install kubectl` |

## 1. Start the Kind cluster

```bash
kind create cluster --name tasklist --config kind/cluster.yaml
```

## 2. Install Camunda 8 into the cluster

```bash
helm repo add camunda https://helm.camunda.io
helm repo update
helm install camunda camunda/camunda-platform \
  --namespace camunda \
  --create-namespace \
  -f kind/camunda-values.yaml
```

Wait for all pods to be ready:

```bash
kubectl wait --for=condition=ready pod --all -n camunda --timeout=300s
```

## 3. Run the BFF locally

```bash
cd bff
./mvnw spring-boot:run
```

The BFF starts on `http://localhost:8080`. Verify with:

```bash
curl http://localhost:8080/actuator/health
# {"status":"UP"}
```

## 4. Run the frontend locally

```bash
cd frontend
npm install
npm run dev
```

The frontend starts on `http://localhost:5173`.

## Running tests

```bash
# BFF
cd bff && ./mvnw test

# Frontend
cd frontend && npm run build
```
