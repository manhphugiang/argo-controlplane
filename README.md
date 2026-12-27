# argo-controlplane

GitOps repository for managing the k3s cluster control plane (starting with self-managed ArgoCD).

## Structure
- `argocd/` — Kustomize overlay for ArgoCD (`install.yaml` + local admin user `manh` + NodePort `31272`).
- `argocd-app.yaml` — ArgoCD `Application` manifest so ArgoCD manages itself and appears in the UI.

## Bootstrap
```bash
kubectl apply -f argocd-app.yaml
```
