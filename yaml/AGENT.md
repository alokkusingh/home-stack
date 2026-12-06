# Agent Guide

## Scope
- This directory contains Kubernetes manifests for Home Stack services and supporting infrastructure, including workloads, services, configuration, ingress, namespaces, network policies, and RBAC.
- Resource names, namespaces, labels/selectors, ports, and configuration references form cross-service and cluster-level contracts.

## Development
- Keep workload selectors aligned with pod labels and service selectors; preserve namespace boundaries and ensure ingress routes and service ports match their targets.
- Treat credentials, certificates, and private keys as sensitive. Prefer references to externally managed Kubernetes Secrets; do not add real secret values to manifests, examples, or logs.
- Preserve least-privilege RBAC and network policies. Review the complete manifest diff and its related ConfigMap/Secret references before proposing changes.
- Do not apply, delete, or otherwise change resources in a live cluster unless explicitly requested.

## Validation
- There is no application build or automated test suite in this directory. When validation is requested, check manifest syntax with `kubectl apply --dry-run=client -f <manifest>` where available; do not use a live apply as a validation shortcut.