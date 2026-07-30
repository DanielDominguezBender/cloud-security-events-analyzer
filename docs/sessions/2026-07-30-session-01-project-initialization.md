# Session 01: Project Initialization

## Date

2026-07-30

## Session Goal

Initialize the Cloud Security Events Analyzer project with a professional GitHub structure and documentation-first workflow.

## Context

This project is being developed as a Bootcamp Capstone project.

The goal is to build a cloud-native mini-SIEM that demonstrates backend development, Docker, Kubernetes, Terraform, Prometheus, Grafana, alerting and cloud security practices.

## Work Completed

- Defined the project idea.
- Selected the project name: Cloud Security Events Analyzer.
- Defined the business context.
- Defined the MVP scope.
- Designed the initial repository structure.
- Created documentation folders.
- Created initial project files.
- Created initial ADRs:
  - ADR 0001: Use FastAPI for the Backend API
  - ADR 0002: Use MongoDB for Security Event Storage
  - ADR 0003: Use Kubernetes for Container Orchestration

## Key Decisions

- Use FastAPI for the backend.
- Use MongoDB for event storage.
- Use Kubernetes for orchestration.
- Start locally before moving to AWS.
- Use Terraform for cloud infrastructure.
- Use Prometheus and Grafana for observability.

## Problems Encountered

None yet.

## Lessons Learned

Starting with documentation helps clarify scope, avoid overengineering and make the project easier to defend during a technical presentation.

## Next Session Goals

- Create the initial FastAPI backend.
- Add `/health` endpoint.
- Add security event model.
- Add event severity classifier.
- Add first unit tests.
