# argo-controlplane

A bare-metal, hybrid-architecture **k3s** homelab exploring **GitOps + Observability + Chaos Engineering + AIOps self-healing**.

## Vision

The goal of this project is to build a realistic, end-to-end **self-healing Kubernetes platform** from scratch:

1. **GitOps Control Plane:** Every workload and platform tool is declared in Git (`AppProject` → `ApplicationSet` → `Application`) using **Helm** and **ArgoCD**.
2. **Continuous Observability:** **Prometheus** and **Grafana** capture steady-state node, cluster, and ArgoCD metrics.
3. **Controlled Chaos:** **Chaos Mesh** injects real pod, network, and resource faults (`PodChaos`, `NetworkChaos`, `StressChaos`) against live workloads (such as `games`).
4. **Autonomous Remediation (AIOps):** **kagent** (via MCP tools for Kubernetes, Prometheus, and Git) detects anomalies, investigates root causes, and proposes or applies fixes—teaching the real-world tradeoffs between imperative cluster fixes and GitOps pull requests.

```mermaid
flowchart LR
    C["Chaos Mesh\n(Inject Fault)"] --> W["Workloads\n(games / apps)"]
    W --> P["Prometheus & Events\n(Detect Anomaly)"]
    P --> K["kagent (AI + MCP)\n(Diagnose Root Cause)"]
    K -->|"GitOps PR / Fix"| G["GitHub\n(argo-controlplane)"]
    G --> A["ArgoCD\n(Sync & Heal)"]
    A --> W
```

---

## Cluster Hardware

| Node | Role | Arch | Specs | Network |
| :--- | :--- | :--- | :--- | :--- |
| `president` | `control-plane` | `amd64` (`x86_64`) | Mac Mini 2018 · 16 GB RAM · 217 GB NVMe | Wired 1 Gbps (`192.168.68.54`) |
| `master` | `worker` | `arm64` | Raspberry Pi 5 · 8 GB RAM | Wired 1 Gbps (`192.168.68.65`) |
| `worker1` | `worker` | `arm64` | Raspberry Pi 5 · 4 GB RAM | Wired 1 Gbps (`192.168.68.64`) |
| `worker2` | `worker` | `arm64` | Raspberry Pi 4 · 4 GB RAM | Wired 1 Gbps (`192.168.68.58`) |

---

## Repository Structure

```text
argo-controlplane/
├── argocd/                     # Self-managed ArgoCD Helm values
├── argocd-app.yaml             # Multi-source Helm Application for ArgoCD itself
├── root-app.yaml               # App-of-Apps root Application watching projects/
└── projects/
    ├── games/                  # AppProject: games (manual sync for chaos testing)
    │   ├── project.yaml
    │   ├── appset.yaml
    │   └── apps/
    │       └── flappy-bird/    # Sample game workload
    ├── observability/          # AppProject: observability
    │   ├── project.yaml
    │   ├── appset.yaml
    │   └── apps/
    │       ├── prometheus/     # Prometheus + kube-state-metrics + node-exporter + ArgoCD scrape
    │       └── grafana/        # Grafana + provisioned dashboards (1860, 15757, 14584)
    ├── chaos-engineering/      # AppProject: chaos-engineering
    │   ├── project.yaml
    │   ├── appset.yaml
    │   └── apps/
    │       └── chaos-mesh/     # Chaos Mesh + Dashboard (k3s containerd socket)
    └── security/               # AppProject: security
        ├── project.yaml
        ├── appset.yaml
        └── apps/
            └── cert-manager/   # cert-manager + CRDs
```

---

## Dashboards & Access

| Service | URL | Notes |
| :--- | :--- | :--- |
| **ArgoCD UI** | `https://192.168.68.54:31272` | GitOps sync, diff, and resource tree |
| **Grafana** | `http://192.168.68.54:30300` | Node (`1860`), Cluster (`15757`), and ArgoCD (`14584`) dashboards |
| **Chaos Mesh** | `http://192.168.68.54:30233` | Fault injection UI (`securityMode: false` for homelab) |
| **Flappy Bird** | `http://192.168.68.54:30080` | Sample game workload in `flappy-bird` namespace |

---

## Roadmap

- [x] **Phase 1 — Hybrid Cluster & GitOps:** k3s on `president` + 3 Pis, self-managed Helm ArgoCD, App-of-Apps (`root-projects`)
- [x] **Phase 2 — Observability:** Prometheus + Grafana with cluster, node, and ArgoCD dashboards
- [x] **Phase 3 — Chaos Engineering:** Chaos Mesh deployed with k3s containerd integration and webhook TLS sync
- [x] **Phase 4 — Certificate Management:** `cert-manager` deployed under `security` project
- [ ] **Phase 5 — AIOps Self-Healing:** Deploy `kagent` with Kubernetes & Prometheus MCP tools to diagnose and remediate Chaos Mesh faults (via live fixes and GitOps PRs)
- [ ] **Phase 6 — Multiplayer Game Workload:** Build and deploy a Go + Ebitengine Diep.io-style multiplayer arena onto the cluster and stress-test it with Chaos Mesh

---

## Bootstrap

```bash
kubectl apply --server-side -f argocd-app.yaml
kubectl apply -f root-app.yaml
```
