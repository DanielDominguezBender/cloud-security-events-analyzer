# Cloud Security Events Analyzer

Cloud Security Events Analyzer is a cloud-native mini-SIEM designed to ingest, classify, store, monitor and alert on security events.

The project is built as a Capstone project to demonstrate backend development, containerization, Kubernetes orchestration, Infrastructure as Code, observability and cloud security practices.

## Problem Statement

Small and medium-sized companies often lack centralized visibility over security events such as failed SSH logins, firewall blocks, malware alerts or privilege escalation attempts.

Without a centralized system, security teams may struggle to detect suspicious activity, prioritize incidents and respond quickly.

## Solution

This project provides a lightweight security event analyzer that:

- Receives security events through a REST API.
- Classifies events by severity.
- Stores events in MongoDB.
- Exposes application metrics for Prometheus.
- Displays real-time dashboards in Grafana.
- Triggers alerts when suspicious activity exceeds defined thresholds.
- Runs as a containerized workload on Kubernetes.
- Uses Terraform to provision cloud infrastructure.

## Architecture Overview

```mermaid
flowchart LR
    Client[Security Event Generator] --> API[FastAPI Backend]
    API --> DB[(MongoDB)]
    API --> Metrics[/metrics/]
    Metrics --> Prometheus[Prometheus]
    Prometheus --> Grafana[Grafana]
    Prometheus --> Alertmanager[Alertmanager]
    Alertmanager --> Notifications[Slack / Email / Webhook]

    Docker[Docker Image] --> Registry[ECR or DockerHub]
    Registry --> K8s[Kubernetes Cluster]
    Terraform[Terraform] --> Cloud[AWS Infrastructure]
    Cloud --> K8s
```

## Tech Stack

Area	Technology
Backend	Python, FastAPI
Database	MongoDB
Containers	Docker
Registry	Amazon ECR / DockerHub
Orchestration	Kubernetes
Infrastructure as Code	Terraform
Monitoring	Prometheus
Dashboards	Grafana
Alerts	Alertmanager
CI/CD	GitHub Actions
Security	Kubernetes Secrets, RBAC, Network Policies, Trivy


## Project Goals

Build a real backend API for security event ingestion.
Apply cloud-native development practices.
Containerize the application with Docker.
Deploy the application using Kubernetes.
Provision infrastructure using Terraform.
Integrate monitoring and dashboards with Prometheus and Grafana.
Add security controls and cost-aware decisions.
Document the project as a professional portfolio case study.


## Repository Structure

app/                  Application source code
tests/                Automated tests
scripts/              Utility and event generation scripts
k8s/                  Kubernetes manifests
monitoring/           Prometheus, Grafana and alerting configuration
infra/                Terraform infrastructure code
docs/adr/             Architecture Decision Records
docs/architecture/    Architecture documentation
docs/sessions/        Daily work session notes
docs/lessons-learned/ Lessons learned during the project
docs/troubleshooting/ Errors and fixes
docs/testing/         Testing strategy and results
docs/security/        Security decisions and controls
docs/cost-estimation/ Cost analysis
docs/diagrams/        Architecture diagrams
.github/workflows/   CI/CD pipelines


## Current Status

Project initialization phase.


## Roadmap

See ROADMAP.md.


## Documentation

Document	Description
Project Charter	Project scope, goals and business context
Roadmap	Delivery phases
Architecture Docs	Architecture decisions and diagrams
ADR	Architecture Decision Records
Sessions	Work session logs
Troubleshooting	Problems and solutions
Lessons Learned	Technical and project reflections
Testing	Testing strategy
Security	Security practices
Cost Estimation	Cloud cost considerations


## Business Impact

This project helps security and operations teams improve visibility over suspicious activity, reduce detection time and prioritize incidents using cloud-native observability.


## License

This project is licensed under the MIT License.


## PROJECT CHARTER

Archivo: `PROJECT_CHARTER.md`
