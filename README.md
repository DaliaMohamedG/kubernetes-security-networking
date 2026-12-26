# Phishing Detection — Kubernetes Security & Networking

A containerized multi-tier Phishing Detection application deployed on **Kubernetes (Minikube)** with a focus on security, network isolation, and immutable container images.

## Architecture
- **Frontend:** Nginx serving `index.html` packaged as a custom immutable Docker image (`daliamohamed04/phishing-frontend:v1.0`).
- **Backend:** API service (`daliamohamed04/phishing-backend:v1`).
- **Database:** MySQL 8.0 with persistent storage.
- **Networking & Security:** Services, Ingress, and NetworkPolicies for controlled pod-to-pod communication.

## Key Engineering Decision
Originally, the frontend used an `initContainer` to fetch `index.html` from GitHub at runtime. To eliminate external runtime dependencies, DNS timeouts (`CoreDNS`), and improve reproducibility, it was refactored into a **custom immutable Docker image** hosted on Docker Hub.

## Project Structure
```text
├── frontend/
│   ├── Dockerfile
│   └── html/index.html
├── backend/
└── project-files/
    └── workloads.yaml
