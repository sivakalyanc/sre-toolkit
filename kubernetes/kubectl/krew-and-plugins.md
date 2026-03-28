# Krew & Essential kubectl Plugins

## Install Krew (Plugin Manager)

```bash
(
  set -x; cd "$(mktemp -d)" &&
  OS="$(uname | tr '[:upper:]' '[:lower:]')" &&
  ARCH="$(uname -m | sed -e 's/x86_64/amd64/' -e 's/aarch64/arm64/')" &&
  KREW="krew-${OS}_${ARCH}" &&
  curl -fsSLO "https://github.com/kubernetes-sigs/krew/releases/latest/download/${KREW}.tar.gz" &&
  tar zxvf "${KREW}.tar.gz" &&
  ./"${KREW}" install krew
)
```

Add krew to your PATH. Append to `~/.bashrc` or `~/.zshrc`:

```bash
export PATH="${KREW_ROOT:-$HOME/.krew}/bin:$PATH"
```

Reload your shell:

```bash
source ~/.bashrc  # or source ~/.zshrc
```

Verify:

```bash
kubectl krew version
```

## Install Recommended Plugins

```bash
kubectl krew install stern ctx ns resource-capacity neat tree access-matrix
```

## Plugin Reference

### stern — Multi-pod log streaming

Tail logs from multiple pods simultaneously, color-coded by pod name.

```bash
# Stream logs from all pods matching a name
kubectl stern api-gateway

# Last 5 minutes only
kubectl stern api-gateway --since 5m

# Filter by container name
kubectl stern api-gateway -c nginx

# JSON logs piped to jq
kubectl stern api-gateway -o json | jq '.message'
```

### ctx — Context switcher

Switch between clusters without typing full context names.

```bash
# Interactive menu
kubectl ctx

# Direct switch
kubectl ctx prod-aks
```

### ns — Namespace switcher

Switch default namespace quickly.

```bash
# Interactive menu
kubectl ns

# Direct switch
kubectl ns monitoring
```

### resource-capacity — Cluster resource overview

Shows CPU/memory requests, limits, and utilization per node. Useful for spotting overcommitted or underutilized AKS nodes.

```bash
# Cluster-wide summary
kubectl resource-capacity

# Per-pod breakdown sorted by CPU requests
kubectl resource-capacity --pods --sort cpu.requests
```

### neat — Clean YAML output

Strips Kubernetes-managed metadata (`managedFields`, `resourceVersion`, etc.) from YAML output.

```bash
# Clean YAML of a running resource
kubectl neat get deployment api-gateway -o yaml

# Drift detection against local manifest
diff <(kubectl neat get deployment api-gateway -o yaml) deployment.yaml
```

### tree — Resource ownership hierarchy

Visualize Deployment -> ReplicaSet -> Pod relationships.

```bash
kubectl tree deployment api-gateway
```

### access-matrix — RBAC visibility

Shows a permission matrix for the current user or a specific identity.

```bash
# Current user's permissions in a namespace
kubectl access-matrix --namespace production

# Check another user's access
kubectl access-matrix --as developer@company.com
```

> **Note:** On AKS, this only shows Kubernetes RBAC. Azure AD role assignments must be audited separately via `az role assignment list`.

## Updating Plugins

```bash
kubectl krew upgrade
```
