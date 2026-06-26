# Kubernetes Attack & Defense Lab

This project demonstrates real-world Kubernetes security risks, attacks, and mitigations using a hands-on lab environment.

## Objectives
- Learn Kubernetes security vulnerabilities
- Perform controlled attacks (educational)
- Apply security best practices (DevSecOps)
- Monitor runtime threats

## Stack
- Kubernetes (Minikube)
- Docker
- Falco (runtime security)
- Prometheus + Grafana (monitoring)
- kubectl + YAML

## Setup

```bash
minikube start
kubectl apply -f vulnerable-app/

Shared here for exculsively defending your own kunbernetes cluster and workloads
