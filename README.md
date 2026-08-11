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

## Tool Logos & Visual Reference

### Containerization
| Docker | Buildah | Podman |
|:---:|:---:|:---:|
| ![Docker](https://www.docker.com/wp-content/uploads/2023/04/docker-logo-blue.png) | ![Buildah](https://buildah.io/images/buildah.png) | ![Podman](https://podman.io/images/podman.png) |

### Orchestration & Scheduling
| Kubernetes | Helm | Nomad | K3s |
|:---:|:---:|:---:|:---:|
| ![Kubernetes](https://kubernetes.io/images/kubernetes-logo.svg) | ![Helm](https://helm.sh/img/helm.svg) | ![Nomad](https://www.datocms-assets.com/2885/1629833229-nomad.svg) | ![K3s](https://k3s.io/img/k3s-logo-light.svg) |

### Infrastructure as Code
| Terraform | Pulumi | AWS CloudFormation | Ansible |
|:---:|:---:|:---:|:---:|
| ![Terraform](https://www.datocms-assets.com/2885/1629933242-terraform-logo.svg) | ![Pulumi](https://www.pulumi.com/logos/brand/avatar-on-white.png) | ![AWS CloudFormation](https://a0.awsstatic.com/libra-css/images/logos/aws_logo_smile_1200x630.png) | ![Ansible](https://www.ansible.com/images/project-images/ansible-logo.svg) |

### CI/CD
| Jenkins | GitHub Actions | GitLab CI | CircleCI | Argo CD | Tekton |
|:---:|:---:|:---:|:---:|:---:|:---:|
| ![Jenkins](https://www.jenkins.io/images/logos/jenkins/jenkins.png) | ![GitHub Actions](https://github.githubassets.com/images/modules/site/features/actions-icon-actions.svg) | ![GitLab CI](https://about.gitlab.com/images/press/logo/png/gitlab-icon-rgb.png) | ![CircleCI](https://circleci.com/favicon.ico) | ![Argo CD](https://argoproj.github.io/argo-cd/assets/logo.png) | ![Tekton](https://tekton.dev/images/tekton-logo-color.png) |

### Monitoring & Observability
| Prometheus | Grafana | Loki | Elasticsearch | Jaeger | OpenTelemetry |
|:---:|:---:|:---:|:---:|:---:|:---:|
| ![Prometheus](https://prometheus.io/assets/prometheus_logo_grey.svg) | ![Grafana](https://grafana.com/static/assets/img/fav32.png) | ![Loki](https://grafana.com/static/assets/img/fav32.png) | ![Elasticsearch](https://www.elastic.co/favicon.ico) | ![Jaeger](https://www.jaegertracing.io/img/jaeger-icon-reverse.svg) | ![OpenTelemetry](https://opentelemetry.io/img/logos/opentelemetry-logo-nav.png) |

### Service Mesh & Networking
| Istio | Linkerd | Traefik | Envoy |
|:---:|:---:|:---:|:---:|
| ![Istio](https://istio.io/latest/favicons/favicon.ico) | ![Linkerd](https://linkerd.io/images/favicons/logo.png) | ![Traefik](https://traefik.io/static/traefik-logo-roundrect.png) | ![Envoy](https://www.envoyproxy.io/img/envoy-logo.png) |

### Security & Secrets
| Vault | Trivy | Snyk | Clair |
|:---:|:---:|:---:|:---:|
| ![Vault](https://www.vaultproject.io/img/favicons/favicon.ico) | ![Trivy](https://aquasecurity.github.io/trivy/favicon.png) | ![Snyk](https://snyk.io/favicon.ico) | ![Clair](https://github.com/quay/clair/blob/main/logo.png?raw=true) |

### Artifact & Registry
| Harbor | Nexus | GitHub Packages |
|:---:|:---:|:---:|
| ![Harbor](https://goharbor.io/img/favicon.ico) | ![Nexus](https://www.sonatype.com/favicon.ico) | ![GitHub Packages](https://github.githubassets.com/favicon.ico) |

### Build & Provisioning
| Packer | Skaffold | BuildKit |
|:---:|:---:|:---:|
| ![Packer](https://www.datocms-assets.com/2885/1629933242-packer-logo.svg) | ![Skaffold](https://skaffold.dev/images/skaffold-logo.png) | ![BuildKit](https://moby.com/images/moby-projects/buildkit.png) |

### Automation & Scripting
| Make | Task |
|:---:|:---:|
| ![Make](https://www.gnu.org/software/make/images/make.gif) | ![Task](https://taskfile.dev/img/logo.svg) |

### Other Useful Tools
| Vagrant | Consul | Fluentd | Nginx |
|:---:|:---:|:---:|:---:|
| ![Vagrant](https://www.datocms-assets.com/2885/1629932675-vagrant-logo.svg) | ![Consul](https://www.datocms-assets.com/2885/1629833229-consul.svg) | ![Fluentd](https://www.fluentd.org/images/logo/fluentd-logo.png) | ![Nginx](https://nginx.org/nginx.png) |

---

Contributions welcome — open a PR to add more tools, groupings, or deeper descriptions.
