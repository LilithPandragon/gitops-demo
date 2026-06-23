# gitops-demo

GitOps-Demo-Repository für Argo CD mit drei Deployment-Mustern:

| Muster | Steuerung | Quelle im Repo |
|--------|-----------|----------------|
| Einzelne Application | `nginx.yaml`, `podinfo.yaml` | `apps/` |
| ApplicationSet (Verzeichnisse) | `appset.yaml` | `appset-apps/*` |
| ApplicationSet (Helm + Values) | `appset-charts.yaml` | `appset-charts/**/config.yaml` |

Repository: `https://github.com/LilithPandragon/gitops-demo.git`

## Voraussetzungen

- Kubernetes-Cluster mit Zugriff via `kubectl`
- Argo CD installiert (Namespace `argocd`)
- Dieses Repo auf GitHub gepusht (Branch `main`)
- Argo CD **>= 2.6** (Multi-Source / Helm + Git-Values für `appset-charts.yaml`)

## Repo in Argo CD hinterlegen

Falls das Repo noch nicht bekannt ist, einmalig in Argo CD anlegen:

```bash
# UI: Settings → Repositories → Connect Repo
# oder per CLI (Beispiel für öffentliches Repo):
argocd repo add https://github.com/LilithPandragon/gitops-demo.git
```

## Anstarten mit `kubectl apply`

Die YAML-Dateien im Repo-Root definieren **Argo CD selbst** (Applications, ApplicationSets, AppProject). Die laufen nicht „von allein“ aus Git – du trägst sie einmal in den Cluster ein:

```bash
# 1) AppProject (wird von team-a benötigt)
kubectl apply -f project.yaml

# 2) Einzelne Applications
kubectl apply -f nginx.yaml -f podinfo.yaml

# 3) ApplicationSets (erzeugen weitere Applications automatisch)
kubectl apply -f appset.yaml -f appset-charts.yaml

# 4) Optional: Application mit eingeschränktem AppProject + externem Repo
kubectl apply -f team-a.yaml
```

Reihenfolge ist wichtig: `project.yaml` vor `team-a.yaml`.

Nach dem Apply kurz warten (ca. 30–60 Sekunden), bis Argo CD das Repo gelesen und gesynct hat.

## Was du in der Argo-CD-UI siehst

Argo CD UI öffnen (z. B. Port-Forward):

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
# Browser: https://localhost:8080
```

### ApplicationSets (unter *ApplicationSets*)

| Name | Erzeugt Applications für |
|------|--------------------------|
| `apps` | jeden Ordner unter `appset-apps/` |
| `charts` | jeden Ordner unter `appset-charts/` mit `config.yaml` |

### Applications (unter *Applications*)

Nach dem ersten Sync solltest du u. a. folgende Apps sehen:

| Application | Typ | Namespace im Cluster | Inhalt |
|-------------|-----|----------------------|--------|
| `nginx` | Application | `nginx` | Pod aus `apps/nginx/` |
| `podinfo` | Application | `podinfo` | Pod aus `apps/podinfo/` |
| `apps-fancy-app` | vom ApplicationSet | `apps-fancy-app` | Pod + ConfigMap |
| `apps-gitops-test-app` | vom ApplicationSet | `apps-gitops-test-app` | Pod + ConfigMap |
| `apps-nginx` | vom ApplicationSet | `apps-nginx` | Pod |
| `apps-podinfo` | vom ApplicationSet | `apps-podinfo` | Pod |
| `chart-podinfo` | vom ApplicationSet | `chart-podinfo` | Helm-Chart podinfo (5 Replicas) |
| `team-a` | Application | `argocd` | externes Repo `thschue/my-team-repo` |

### Status in der UI

- **Synced** (grün): Cluster entspricht Git
- **OutOfSync** (gelb): Änderung in Git, Sync steht noch aus oder läuft gerade
- **Healthy** / **Progressing** / **Degraded**: Zustand der Workloads

Alle Apps haben **automated sync** (`prune` + `selfHeal`). Nach einem Git-Push synct Argo CD in der Regel von selbst – kein manueller Sync nötig.

In der App-Detailansicht siehst du den **Resource Tree** (Pod, ConfigMap, Deployment, Service …) und kannst Manifeste mit dem Live-Zustand vergleichen.

## Im Cluster nachschauen

```bash
# Alle von Argo verwalteten Namespaces
kubectl get ns | grep -E 'nginx|podinfo|apps-|chart-'

# Pods der einzelnen Apps
kubectl get pods -n nginx
kubectl get pods -n apps-fancy-app
kubectl get pods -n chart-podinfo

# ApplicationSets und Applications in Argo
kubectl get applicationsets -n argocd
kubectl get applications -n argocd
```

## Änderungen aus Git übernehmen

1. Datei im Repo ändern (z. B. `apps/nginx/pod.yaml` oder `appset-charts/podinfo/values.yaml`)
2. Committen und nach `main` pushen
3. Argo CD erkennt die Änderung und synct automatisch

**Ausnahme:** Änderungen an `appset.yaml`, `appset-charts.yaml`, `nginx.yaml` usw. (die Argo-Steuerung selbst) musst du nach dem Push erneut anwenden:

```bash
kubectl apply -f appset.yaml -f appset-charts.yaml
```

Neuen App-Ordner unter `appset-apps/<name>/` anlegen → ApplicationSet erzeugt `apps-<name>` automatisch.  
Neuen Helm-Ordner unter `appset-charts/<name>/` mit `config.yaml` + `values.yaml` → ApplicationSet erzeugt `chart-<name>`.

## Repo-Struktur

```
apps/                    # Manifeste für nginx.yaml & podinfo.yaml
appset-apps/             # je Unterordner → eine Application (appset.yaml)
appset-charts/           # Helm-Apps via config.yaml (appset-charts.yaml)
  podinfo/
    config.yaml          # myRepoURL, myChart, myVersion
    values.yaml          # Helm-Values aus Git
project.yaml             # AppProject my-first-webserver
nginx.yaml               # Application → apps/nginx
podinfo.yaml             # Application → apps/podinfo
team-a.yaml              # Application → externes Team-Repo
appset.yaml              # ApplicationSet (Directory Generator)
appset-charts.yaml       # ApplicationSet (Git File + Helm Multi-Source)
```
