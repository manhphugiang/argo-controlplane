# argo-controlplane

GitOps repository for managing the k3s cluster control plane using **Helm** + ArgoCD.

## Structure
- `argocd/values.yaml` — Helm value overrides for the official `argo-cd` chart (local admin user `manh` + NodePort `31272`).
- `argocd-app.yaml` — Multi-source ArgoCD `Application` that pulls the `argo-cd` Helm chart and applies `argocd/values.yaml`.

## Bootstrap
```bash
kubectl apply -f argocd-app.yaml
```
