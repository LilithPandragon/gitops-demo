# GitOps Demo Repository

Dieses Repository demonstriert verschiedene Argo-CD-Deployment-Muster:

| Muster | Datei | Quelle |
|--------|-------|--------|
| Einzelne Application | `nginx.yaml`, `podinfo.yaml` | `apps/` |
| ApplicationSet (Directory) | `team-a.yaml` | `appset-apps/*` |
| ApplicationSet (Git File / Helm) | `appset.yaml` | `appset-charts/*/config.yaml` |

## Struktur

```
apps/              # Manifeste für einzelne Applications
appset-apps/       # Manifeste für ApplicationSet (Directory Generator)
appset-charts/     # Helm-Konfiguration für ApplicationSet (File Generator)
project.yaml       # AppProject
nginx.yaml         # Argo CD Application → apps/nginx
podinfo.yaml       # Argo CD Application → apps/podinfo
team-a.yaml        # ApplicationSet → appset-apps/*
appset.yaml        # ApplicationSet → appset-charts/*/config.yaml
```

## Voraussetzungen

- Kubernetes-Cluster mit Argo CD
- Repository: `https://github.com/LilithPandragon/gitops-demo.git`

## Anwenden

```bash
kubectl apply -f project.yaml
kubectl apply -f nginx.yaml -f podinfo.yaml
kubectl apply -f team-a.yaml -f appset.yaml
```
