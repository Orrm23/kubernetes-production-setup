
# 🔥 Kubernetes Production Setup


---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Features](#features)
- [Getting Started](#getting-started)
- [Debugging Experience](#debugging-experience)
- [Future Roadmap](#future-roadmap)
- [About Me](#about-me)
- [Connect](#connect)
- [License](#license)

---

## Overview

This repository demonstrates a **production-level Kubernetes setup** designed from scratch.  
It covers core DevOps workflows, including deployment, scaling, routing, secure configuration management, and robust debugging practices.

> **Highlights:**  
> - Systems-level understanding (not just cookbook tutorials)  
> - Clean, readable, and production-grade manifests  
> - Useful reference for DevOps interviews, learning, or real deployments  

---

## Architecture

![Architecture Diagram](https://raw.githubusercontent.com/Orrm23/kubernetes-production-setup/main/assets/k8s-architecture.png)
<details>
<summary>Click to view text diagram</summary>

```
      🌐 User Request
            │
            ▼
|------ Ingress (Routing) ------|
            │
            ▼
|------ Service (Load Balancing)|
            │
            ▼
|------ Pods (Scaling, Healing)-|
            │
            ▼
|------ Container (NGINX) -----|
```
</details>

---

## Tech Stack

- ☸️ **Kubernetes** via [kind](https://kind.sigs.k8s.io/)
- 🐳 **Docker**
- 🌐 **NGINX** Ingress Controller
- 📦 YAML Manifests (`deployment.yaml`, `service.yaml`, `configmap.yaml`, `secret.yaml`, `ingress.yaml`)
- 🛡️ **ConfigMap** & **Secrets**

---

## Features

- ✅ Production-style Deployment & Scaling
- ✅ Self-Healing Pods (managed by K8s)
- ✅ Rolling Updates (Zero Downtime)
- ✅ Ingress Routing (with NGINX)
- ✅ Dynamic configuration (ConfigMap & Secrets)
- ✅ Troubleshooting and Debugging best practices

You can find all configuration files in the repo:
- [`deployment.yaml`](deployment.yaml)
- [`service.yaml`](service.yaml)
- [`ingress.yaml`](ingress.yaml)
- [`configmap.yaml`](configmap.yaml)
- [`secret.yaml`](secret.yaml)

---

## Getting Started

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [kind](https://kind.sigs.k8s.io/)

### Quick Start

```bash
# 1. Create Kubernetes cluster
kind create cluster

# 2. Deploy manifests
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f configmap.yaml
kubectl apply -f secret.yaml
kubectl apply -f ingress.yaml

# 3. Check resources and access app
kubectl get pods
kubectl get services
kubectl get ingress
```

<details>
<summary>How to cleanup</summary>

```bash
kind delete cluster
```
</details>

---

## Debugging Experience

- Fixed Docker DNS/image pull issues in air-gapped environments
- Quickly resolved YAML and manifest validation errors
- Debugged Ingress webhook/networking failures
- Verified environment variables and secret injection in running pods  
- Used `kubectl logs`, `kubectl describe`, and port-forwarding for live troubleshooting

---

## Future Roadmap

- 🔒 Enable HTTPS with Cert-Manager
- ⚡ Integrate automated CI/CD (GitHub Actions)
- 📊 Add monitoring with Prometheus & Grafana
- ☁️ Provide public cloud deployment guides (AWS/GCP)
- 🛠️ Helm chartization for easy reuse

[Have a feature suggestion? Open an issue!](https://github.com/Orrm23/kubernetes-production-setup/issues)

---

## About Me

**Burhan Yousuf**  
DevOps Engineer | AI / Platform Engineering

- 🚀 Building scalable, resilient infrastructure and intelligent platforms
- ☁️ Focused on Cloud, Kubernetes, DevOps, AI engineering

---

## Connect

- 🌐 Portfolio: [burhanyousufwani-github-io.vercel.app](https://burhanyousufwani-github-io.vercel.app/)
- 💼 LinkedIn: [burhan-yusuf](https://www.linkedin.com/in/burhan-yusuf)

---

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for more information.

---

> ⭐ *If this project helped you, please give it a star! Feedback & contributions are welcome.*
