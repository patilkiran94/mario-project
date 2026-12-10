# 🍄 Mario on Kubernetes: GitOps Deployment

Super Mario running on a self-managed Kubernetes cluster, exposed through Traefik Ingress, monitored with Prometheus and Grafana, and kept in sync with Git by ArgoCD.

This repository holds the Kubernetes manifests and the Jenkins pipeline for the Mario half of a two-app lab. The other half is the [portfolio website](https://github.com/patilkiran94/website-project).

## Architecture

```
GitHub (this repo, k8s/)
   │
   ├── Jenkins ── validates manifests, triggers sync, smoke tests
   │
   └── ArgoCD ── watches Git, applies changes, self-heals drift
                    │
                    ▼
            Kubernetes cluster (kubeadm, 2 nodes)
                    │
   Traefik Ingress ─┴─> mario Service ─> 2 × Mario pods
                                           │
            Prometheus + Grafana (metrics) │ Loki + Alloy (logs)
```

## Tech stack

| Area | Tool |
|------|------|
| Orchestration | Kubernetes (kubeadm), containerd |
| Ingress | Traefik |
| CI | Jenkins |
| GitOps | ArgoCD (auto-sync, prune, self-heal) |
| Metrics and alerts | Prometheus, Grafana, Alertmanager |
| Logs | Loki, Grafana Alloy |
| App image | `pengbai/docker-supermario` |

## Repository layout

```
mario-project/
├── k8s/
│   ├── 00-namespace.yaml     # mario namespace
│   ├── 01-deployment.yaml    # 2 replicas, probes, resource limits
│   ├── 02-service.yaml       # NodePort service
│   ├── 03-alerts.yaml        # PrometheusRule (MarioNoReadyPods, MarioRestarting)
│   └── 04-ingress.yaml       # Traefik Ingress, path /
├── Jenkinsfile
└── README.md
```

## Prerequisites

- A running Kubernetes cluster and `kubectl` access
- Traefik installed as the Ingress controller
- kube-prometheus-stack installed (the alert rules need the `PrometheusRule` CRD)
- ArgoCD installed (optional if you apply manifests manually)

## Quick start

Apply the manifests directly:

```bash
kubectl apply -f k8s/
kubectl get pods,svc -n mario -o wide
```

Or let ArgoCD manage them:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: mario
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/patilkiran94/mario-project.git
    targetRevision: main
    path: k8s
  destination:
    server: https://kubernetes.default.svc
    namespace: mario
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

Once ArgoCD manages the namespace, avoid manual `kubectl` changes there. Self-heal reverts them.

## Alerts

| Alert | Fires when | Severity |
|-------|------------|----------|
| `MarioNoReadyPods` | No Mario pod has been ready for 2 minutes | critical |
| `MarioRestarting` | More than 2 container restarts in 10 minutes | warning |

Both rules use kube-state-metrics, so the app needs no `/metrics` endpoint. `MarioNoReadyPods` uses `absent()` because `count()` of an empty result is empty rather than zero, so an alert built on it never fires.

To test it:

```bash
kubectl scale deploy mario -n mario --replicas=0   # alert fires after ~2-3 min
kubectl scale deploy mario -n mario --replicas=2
```

If ArgoCD self-heal is on, it will restore the replicas on its own.

## Verify

```bash
curl -sI http://<node-ip>:30081/                           # NodePort
curl -sI -H "Host: <your-domain>" http://<node-ip>/        # through Traefik
```

Replace `<node-ip>` and `<your-domain>` with your own values.

## Screenshots

Add images to a `docs/` folder and link them here:

```markdown
![Mario running](docs/mario.png)
![ArgoCD](docs/argocd.png)
![Grafana](docs/grafana.png)
```

## Lessons learned

- A leftover `ValidatingWebhookConfiguration` from a removed ingress-nginx install blocked new Ingress objects until it was deleted.
- Helm values files are not Kubernetes manifests, so keep them out of the `k8s/` folder that `kubectl apply -f` and ArgoCD read.

## Roadmap

- [ ] Persistent storage for Prometheus, Grafana and Loki
- [ ] HTTPS with Let's Encrypt
- [ ] Alertmanager notifications (Slack or email)

## Related

- [website-project](https://github.com/patilkiran94/website-project): portfolio site with a Docker build and Trivy scan stage

## Author

**Kiran Patil**, Senior Engineer
[GitHub](https://github.com/patilkiran94) · [LinkedIn](https://www.linkedin.com/in/kiran-patil-8a9148104/)
