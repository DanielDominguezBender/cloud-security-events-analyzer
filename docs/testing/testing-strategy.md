# Testing Strategy

## Goal

Ensure that the Cloud Security Events Analyzer works correctly across backend logic, API endpoints, containers and Kubernetes deployment.

## Test Levels

| Level | Purpose |
|---|---|
| Unit tests | Validate isolated business logic |
| API tests | Validate FastAPI endpoints |
| Integration tests | Validate MongoDB persistence |
| Container tests | Validate Docker image behavior |
| Kubernetes tests | Validate deployment health |
| Monitoring tests | Validate metrics and alerts |

## Initial Test Scope

The first tests will cover:

- Health endpoint.
- Event severity classifier.
- Event creation endpoint.
- Stats endpoint.

## Future Test Scope

- MongoDB integration.
- Prometheus metrics exposure.
- Docker container startup.
- Kubernetes readiness and liveness probes.
- Alert rule triggering.

## Tools

- pytest
- FastAPI TestClient
- Docker
- kubectl
- Prometheus UI
- Grafana dashboard validation
