# Todo Application — Configuration Repository

Kubernetes manifests, ArgoCD applications, and Envoy Gateway configuration for the todo application.

## Repository structure

```
├── base/                    # Kustomize base (all K8s resources)
│   ├── kustomization.yaml
│   ├── configmap.yaml
│   ├── todo-app-deploy.yaml
│   ├── todo-backend-deploy.yaml
│   ├── broadcaster-deploy.yaml
│   ├── todo-pg-stset.yaml
│   ├── nats-deploy.yaml
│   └── ... (services, HPA, secrets)
├── overlays/
│   ├── staging/             # Staging environment overlay
│   │   ├── kustomization.yaml
│   │   ├── configmap-patch.yaml
│   │   ├── route.yaml
│   │   └── pv.yaml, pvc.yaml
│   └── production/          # Production environment overlay
│       ├── kustomization.yaml
│       ├── configmap-patch.yaml
│       ├── route.yaml
│       ├── cronjob-db-backup.yaml
│       └── pv.yaml, pvc.yaml
├── argocd/
│   ├── root.yaml            # Root ArgoCD Application (watches apps/)
│   └── apps/
│       ├── staging-application.yaml
│       └── production-application.yaml
├── envoy/                   # Envoy Gateway resources
│   ├── gatewayclass.yaml
│   ├── gateway.yaml
│   └── install.yaml
└── .github/workflows/       # FitHub Actions workflows
    └── update-production.yaml
```

## Environments

| Environment | Namespace | Trigger | Notes |
|-------------|-----------|---------|-------|
| **Staging** | `staging` | Push to `main` in code-repo | URL prefix `/staging`, broadcaster logs only, no DB backup |
| **Production** | `production` | Tag push in code-repo | No URL prefix, Telegram notifications, daily DB backup to S3 |

## Deployment

### Prerequisites

1. Kubernetes cluster
2. Envoy Gateway installed:
   ```bash
   helm upgrade --install eg oci://docker.io/envoyproxy/gateway-helm \
     --version v1.10.0 -n envoy-gateway-system --create-namespace
   ```
3. Apply GatewayClass and Gateway:
   ```bash
   kubectl apply -f envoy/gatewayclass.yaml -f envoy/gateway.yaml
   ```
4. ArgoCD installed:  
   ```bash
   kubectl create namespace argocd
   kubectl apply -n argocd --server-side --force-conflicts \
   -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
   ```
5. Edit ConfigMap `argocd-cmd-params-cm`, adding
   ```yaml
   data:
     server.basehref: /argocd
     server.insecure: 'true' # HTTPS off
     server.rootpath: /argocd
     server.session.cookie.path: /argocd
   ``` 
   Then, restart argocd-server: `kubectl rollout restart deployment argocd-server -n argocd`.  
   The ArgoCD will be available at http://yourClusterAddress/argocd
6. Create secrets for your environments (they are managed outside of ArgoCD):
   ```bash
   # "todo-secret" with DB password (for staging and production)
   kubectl create namespace staging
   kubectl create secret generic todo-secret -n staging \
   --from-literal=DB_PASSWORD="postgres staging password" \
   --dry-run=client -o yaml | kubectl apply -f -
   kubectl create namespace production
   kubectl create secret generic todo-secret -n production \
   --from-literal=DB_PASSWORD="postgres production password" \
   --dry-run=client -o yaml | kubectl apply -f -

   # "broadcaster-secret" for sending Telegram notifications (production only)
   kubectl create secret generic broadcaster-secret -n production \
   --from-literal=BROADCASTER_AUTH_TOKEN="your Telegram token" \
   --from-literal=BROADCASTER_CHAT_ID="your chat ID" \
   --dry-run=client -o yaml | kubectl apply -f -

   # Restart broadcaster if it's currently running
   kubectl rollout restart deployment broadcaster -n production
   ```
7. Config ConfigMaps for environments (`[./overlays](./overlays)`) - `BACKEND_BASE_URL`, `PROXY_URL` (Telegram proxy), `ROUTE_SUFFIX` (URL suffix for a specific environment), etc.

### Deploy with ArgoCD

```bash
# Both staging and production (root manifest applies everything in argocd/apps subfolder)
kubectl apply -f argocd/root.yaml
```

