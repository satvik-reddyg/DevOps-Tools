# DevOps-Tools

A curated list of useful DevOps tools and technologies, grouped by category with short descriptions.

## Tools breakdown

- Containerization
  - Docker — Build, ship, and run containerized applications.
  - Buildah — Build OCI container images without a full container runtime.
  - Podman — Daemonless container engine compatible with Docker CLI.

- Orchestration & Scheduling
  - Kubernetes — Container orchestration for deploying, scaling, and managing containerized applications.
  - Helm — Kubernetes package manager to define, install, and upgrade applications.
  - Nomad — Simple and flexible scheduler for containers and non-containerized workloads.
  - K3s — Lightweight Kubernetes distribution for edge and resource-constrained environments.

- Infrastructure as Code (IaC)
  - Terraform — Declarative provisioning for multi-cloud infrastructure.
  - Pulumi — Infrastructure as code using general-purpose programming languages.
  - AWS CloudFormation — AWS-native IaC service for defining resources as templates.
  - Ansible Automation Platform — Combines Ansible for IaC and automation at scale.

- Configuration Management
  - Ansible — Agentless automation for configuration, application deployment, and orchestration.
  - Chef — Configuration management using recipes and cookbooks.
  - Puppet — Model-driven configuration management for large infrastructures.
  - SaltStack — Remote execution and configuration management with event-driven automation.

- CI / CD
  - Jenkins — Extensible automation server for building pipelines and jobs.
  - GitHub Actions — CI/CD workflows integrated with GitHub.
  - GitLab CI — Built-in CI/CD for GitLab projects.
  - CircleCI — Hosted CI/CD with flexible workflows.
  - Argo CD / Argo Workflows — GitOps continuous delivery and workflow orchestration for Kubernetes.
  - Tekton — Kubernetes-native framework for creating CI/CD systems.

- Monitoring & Observability
  - Prometheus — Metrics collection and alerting system.
  - Grafana — Visualization and dashboards for metrics and logs.
  - Loki — Log aggregation system designed to work with Prometheus and Grafana.
  - ELK Stack (Elasticsearch, Logstash, Kibana) — Searchable logging and analytics platform.
  - Jaeger — Distributed tracing for monitoring and troubleshooting microservices.
  - OpenTelemetry — Standardized telemetry (traces, metrics, logs) for applications.

- Service Mesh & Networking
  - Istio — Service mesh for traffic management, security, and observability.
  - Linkerd — Lightweight service mesh focused on simplicity and performance.
  - Traefik — Edge router and load balancer for microservices.
  - Envoy — High-performance proxy used by many service meshes.

- Security & Secrets
  - HashiCorp Vault — Secrets management and encryption as a service.
  - Trivy — Vulnerability scanner for containers and code.
  - Snyk — Developer-first security scanning for dependencies and container images.
  - Clair — Static analysis tool for vulnerabilities in container images.

- Artifact & Registry
  - Harbor — Cloud native registry that stores, signs, and scans container images.
  - Nexus / Artifactory — Artifact repositories for binaries and packages.
  - GitHub Packages — Package hosting integrated with GitHub repositories.

- Build & Provisioning
  - Packer — Create machine and container images for multiple platforms from a single source configuration.
  - Skaffold — Easy and repeatable local development workflow for Kubernetes-native applications.
  - BuildKit — Modern build subsystem for Docker images with improved performance.

- Automation & Scripting
  - Make — Classic build automation tool still useful for scripting tasks.
  - Task — Simple, modern task runner for automating development workflows.

- Other useful tools
  - Vagrant — Build and distribute development environments.
  - Consul — Service discovery, configuration, and segmentation.
  - Fluentd — Log collector and forwarder with pluggable architecture.
  - Nginx — High-performance web server and reverse proxy commonly used in deployments.


Contributions welcome — open a PR to add more tools, groupings, or deeper descriptions.
