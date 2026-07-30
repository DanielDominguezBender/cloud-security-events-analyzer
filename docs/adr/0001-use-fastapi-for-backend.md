# ADR 0001: Use FastAPI for the Backend API

## Status

Accepted

## Date

2026-07-30

## Context

The project requires a backend API capable of receiving security events, validating JSON payloads, exposing endpoints and later providing Prometheus metrics.

The backend should be simple enough for a Capstone project but professional enough to demonstrate real-world cloud-native development practices.

## Decision

Use FastAPI as the backend framework.

## Reasons

- Fast development speed.
- Native OpenAPI documentation.
- Strong integration with Pydantic.
- Good fit for REST APIs and microservices.
- Lightweight container footprint.
- Easy integration with Prometheus metrics.

## Alternatives Considered

### Flask

Pros:

- Simple and widely used.
- Lightweight.

Cons:

- Requires additional setup for validation and OpenAPI documentation.

### Node.js / Express

Pros:

- Popular for APIs.
- Good ecosystem.

Cons:

- The project owner is prioritizing Python for security and automation use cases.

### Django

Pros:

- Complete framework.
- Strong ORM and admin interface.

Cons:

- Heavier than needed for a focused microservice.

## Consequences

- The backend will be implemented in Python.
- Pydantic models will be used for request validation.
- OpenAPI documentation will be available automatically through `/docs`.
