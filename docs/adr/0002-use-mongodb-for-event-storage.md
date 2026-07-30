# ADR 0002: Use MongoDB for Security Event Storage

## Status

Accepted

## Date

2026-07-30

## Context

Security events are semi-structured JSON documents. Different event sources may send different fields depending on the system generating the event.

The project needs a database that can store flexible event payloads without requiring a rigid relational schema during the MVP phase.

## Decision

Use MongoDB as the primary event storage database.

## Reasons

- Natural fit for JSON-like security event documents.
- Flexible schema for different event types.
- Easy local development using Docker.
- Can run in Kubernetes for the Capstone demo.
- Can later be replaced by MongoDB Atlas or a managed cloud database.

## Alternatives Considered

### PostgreSQL

Pros:

- Strong consistency.
- SQL querying.
- Production-grade relational database.

Cons:

- Less flexible for changing event schemas during MVP.

### DynamoDB

Pros:

- Fully managed and scalable on AWS.
- Good fit for event ingestion workloads.

Cons:

- Adds AWS-specific dependency too early.
- More complex for local development.

### OpenSearch

Pros:

- Very strong for log analytics and search.

Cons:

- Too heavy for the first version of the Capstone.
- Higher operational complexity.

## Consequences

- Events will be stored as documents.
- The initial deployment may use MongoDB as a Kubernetes workload.
- A future improvement could move storage to MongoDB Atlas or OpenSearch.
