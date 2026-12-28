# DevOps

A collection of reusable GitHub Actions workflows, Docker templates, Kubernetes manifests, and automation scripts for experimenting with DevOps practices.

## Repository Structure

### Kubernetes

- [`k8s-manifest/`](./k8s-manifest/) – Push-based Kubernetes deployment using `sed`-templated Kubernetes manifests.

### Docker

- [`docker-templates/`](./docker-templates/) – Technology-specific Dockerfiles for building container images. docker build commands are executed from reusable workflows in [`.github/workflows`](.github/workflows)

### GitHub Actions Workflows

| Workflow | Description |
|---|---|
| [`build_and_scan.yaml`](./.github/workflows/build_and_scan.yaml) | Picks up application code from `./python`, builds a Docker image, scans it for vulnerabilities, and pushes it to a container registry. |
| [`deploy_to_k8s.yaml`](./.github/workflows/deploy_to_k8s.yaml) | Push-based deployment of applications to Kubernetes. |
| [`executing_scripts.yaml`](./.github/workflows/executing_scripts.yaml) | Executes Bash scripts stored in the `./scripts` directory. |
| [`gunicorn-build.yaml`](./.github/workflows/gunicorn-build.yaml) | Reusable build template for Flask and FastAPI applications using Gunicorn. |

## Technologies

- GitHub Actions
- Docker
- Kubernetes
- Bash
- Python
- Gunicorn

## Purpose

This repository serves as a hands-on playground for learning, experimenting with, and building reusable DevOps automation workflows.