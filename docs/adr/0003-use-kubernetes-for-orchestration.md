# ADR 0003: Use Kubernetes for Container Orchestration

## Status

Accepted

## Date

2026-07-30

## Context

The Capstone requires a Kubernetes deployment including pods, services and monitoring.

The project needs to demonstrate the ability to package, deploy, operate and monitor a backend application in a cloud-native environment.

## Decision

Use Kubernetes as the container orchestration platform.

The project will start with a local Kubernetes environment and later move to Amazon EKS.

## Reasons

- Kubernetes is part of the Capstone requirements.
- It demonstrates cloud-native deployment skills.
- It enables service discovery, self-healing and scaling.
- It integrates well with Prometheus and Grafana.
- It prepares the project for AWS EKS deployment.

## Alternatives Considered

### Docker Compose

Pros:

- Simple for local development.
- Good for early testing.

Cons:

- Does not satisfy the orchestration requirement.
- Less representative of production cloud-native environments.

### AWS ECS

Pros:

- Simpler managed container orchestration on AWS.

Cons:

- The project specifically needs Kubernetes concepts such as pods and services.

## Consequences

- Kubernetes manifests will be maintained in the `k8s/` directory.
- Monitoring manifests will be maintained in the `monitoring/` directory.
- The project will need resource requests, limits, probes and configuration management.
