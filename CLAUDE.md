# Project: auth-service (CI/CD & Kubernetes learning project)

## Purpose
A learning/portfolio project. The main goal is to learn CI/CD, Docker and Kubernetes
hands-on; the second goal is to show solid backend code. Not a production app:
keep things simple and don't over-engineer.

## Scope
A single authentication service:
- Register / login, password hashing
- JWT access token + refresh token
- Postgres for storage, DB migrations
- Health endpoints (liveness / readiness)

Later (not now): Redis, Kafka, more services.

## Setup
- Code and CI on GitHub (public repo), images on GHCR (GitHub Container Registry)
- Kubernetes runs locally on my own machine (Docker Desktop Kubernetes, kind or k3d), no rented server
- Language: TBD (Java/Spring Boot or Go)

## Roadmap (step by step, one at a time)
1. App + Dockerfile, run locally
2. Local Kubernetes: write Deployment / Service / ConfigMap yaml by hand, deploy with `kubectl apply`
3. CI: GitHub Actions running tests + build on every push, push the image to GHCR, branch rules
4. CD: automatic deploy (Argo CD etc.) — only at this stage

## How to work with me
- Keep explanations short and direct; don't plan too far ahead
- I'm learning DevOps: explain what we do in K8s / CI steps and why, but briefly
- I'm already strong at backend (Java, SQL, concurrency, design patterns)
