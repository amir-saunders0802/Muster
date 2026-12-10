# Muster

Muster is a small Go HTTP API that loads a service catalog from YAML and makes
the catalog available through a few simple endpoints.

The application separates catalog loading from the HTTP layer and uses Go's
standard `net/http` package for routing and structured `log/slog` logging.

## Requirements

- Go 1.27 or later
- Docker, if running the container

## Run locally

From the project root, run:

```bash
go run ./cmd/muster-api
```

The API listens on port `8080` and expects the catalog at
`config/services.yaml`.

## Endpoints

### Health check

```bash
curl http://localhost:8080/healthz
```

Returns:

```json
{ "status": "ok" }
```

### List all services

```bash
curl http://localhost:8080/services
```

### Find a service by name

```bash
curl http://localhost:8080/services/payments-api
```

If the service does not exist, the API returns a `404` response.

## Run with Docker

Build the image:

```bash
docker build -t muster:local .
```

Run the container locally:

```bash
docker run --rm -p 8080:8080 muster:local
```

For Kind, load the local image before deploying with Helm:

```bash
kind load docker-image muster:local --name <your-cluster-name>
```

The application is built using a multi-stage Docker build. The final runtime
image uses Distroless, contains no shell or Go build tooling, and runs as a
non-root user.

## Deploy with Helm

Muster uses Helm as its Kubernetes deployment source. Helm packages the
application templates and environment-specific values together, avoiding
separate manifests that can drift out of sync. Kustomize is useful when
composing overlays from shared raw manifests; for Muster, Helm provides the
templating and release management needed for the three environment
configurations.

```bash
helm upgrade --install muster-dev helm/muster \
  --values helm/muster/values-dev.yaml

helm upgrade --install muster-staging helm/muster \
  --values helm/muster/values-staging.yaml

helm upgrade --install muster-prod helm/muster \
  --values helm/muster/values-prod.yaml
```

Lint the chart with each environment's values:

```bash
helm lint helm/muster --values helm/muster/values-dev.yaml
helm lint helm/muster --values helm/muster/values-staging.yaml
helm lint helm/muster --values helm/muster/values-prod.yaml
```

Verify the deployed resources:

```bash
kubectl get deployments,services,configmaps
```

The Deployment pod template includes a checksum of the rendered catalog
ConfigMap. When the catalog changes, `helm upgrade` updates the ConfigMap and
changes the checksum, triggering a Kubernetes rolling update so the application
loads the new catalog.

To access the development API locally, forward the Service port:

```bash
kubectl port-forward service/muster-dev 8080:80
```

Then query the API:

```bash
curl http://localhost:8080/healthz
curl http://localhost:8080/services
```

## Tests

Run all tests with:

```bash
go test ./...
```
