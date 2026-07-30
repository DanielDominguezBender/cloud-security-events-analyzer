# Project Roadmap

## Phase 0: Project Initialization

Status: In Progress

Goals:

- Create GitHub repository.
- Define repository structure.
- Add initial documentation.
- Define project scope and business case.
- Create initial ADRs.
- Prepare first work session log.

Deliverables:

- README.md
- PROJECT_CHARTER.md
- ROADMAP.md
- docs/ structure
- Initial ADRs
- Initial session log

## Phase 1: Backend API

Status: Not Started

Goals:

- Create FastAPI application.
- Add health endpoint.
- Add event ingestion endpoint.
- Add event listing endpoint.
- Add severity classification logic.
- Add basic tests.

Deliverables:

- app/main.py
- app/models.py
- app/classifier.py
- tests/test_health.py
- tests/test_classifier.py

## Phase 2: MongoDB Persistence

Status: Not Started

Goals:

- Add MongoDB connection.
- Store events in MongoDB.
- Add docker-compose for local MongoDB.
- Add repository/service layer.

Deliverables:

- app/database.py
- docker-compose.yml
- MongoDB integration tests

## Phase 3: Dockerization

Status: Not Started

Goals:

- Create production-ready Dockerfile.
- Build application image.
- Run backend container locally.
- Add container documentation.

Deliverables:

- Dockerfile
- .dockerignore
- docs/troubleshooting/docker.md

## Phase 4: Kubernetes Local Deployment

Status: Not Started

Goals:

- Deploy app to local Kubernetes.
- Deploy MongoDB.
- Add ConfigMaps and Secrets.
- Expose backend through Service.

Deliverables:

- k8s/namespace.yaml
- k8s/backend-deployment.yaml
- k8s/backend-service.yaml
- k8s/mongodb-deployment.yaml
- k8s/mongodb-service.yaml

## Phase 5: Observability

Status: Not Started

Goals:

- Add Prometheus metrics endpoint.
- Deploy Prometheus stack.
- Configure ServiceMonitor.
- Create Grafana dashboard.

Deliverables:

- app/metrics.py
- monitoring/servicemonitor.yaml
- monitoring/grafana-dashboard.json

## Phase 6: Alerting

Status: Not Started

Goals:

- Add alert rules.
- Configure Alertmanager.
- Test critical event alerts.

Deliverables:

- monitoring/prometheus-rules.yaml
- docs/architecture/alerting.md

## Phase 7: Infrastructure as Code

Status: Not Started

Goals:

- Create AWS infrastructure using Terraform.
- Provision VPC.
- Provision ECR.
- Provision EKS.
- Configure IAM roles.

Deliverables:

- infra/main.tf
- infra/vpc.tf
- infra/ecr.tf
- infra/eks.tf
- infra/iam.tf

## Phase 8: Cloud Deployment

Status: Not Started

Goals:

- Push Docker image to ECR.
- Deploy workloads to EKS.
- Validate monitoring in cloud.
- Document deployment steps.

Deliverables:

- Cloud deployment guide
- Screenshots
- Demo checklist

## Phase 9: CI/CD

Status: Not Started

Goals:

- Add GitHub Actions.
- Run tests on pull requests.
- Build Docker image.
- Scan image with Trivy.
- Push image to registry.

Deliverables:

- .github/workflows/ci-cd.yaml

## Phase 10: Final Documentation

Status: Not Started

Goals:

- Complete README.
- Add architecture documentation.
- Add cost estimation.
- Add security review.
- Add lessons learned.
- Add final demo guide.

Deliverables:

- docs/demo-guide.md
- docs/security/
- docs/cost-estimation/
- docs/lessons-learned/
