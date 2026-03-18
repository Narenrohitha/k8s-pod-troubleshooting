<div align="center">

<!-- HERO BANNER — inline SVG, always renders on GitHub -->
<svg width="900" height="180" viewBox="0 0 900 180" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <linearGradient id="bg" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%"   stop-color="#0a0a0a"/>
      <stop offset="40%"  stop-color="#1a0a2e"/>
      <stop offset="100%" stop-color="#16213e"/>
    </linearGradient>
    <linearGradient id="tg" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%"   stop-color="#ffffff"/>
      <stop offset="45%"  stop-color="#326ce5"/>
      <stop offset="100%" stop-color="#00d4ff"/>
    </linearGradient>
  </defs>
  <rect width="900" height="180" fill="url(#bg)" rx="12"/>
  <rect width="898" height="178" x="1" y="1" fill="none" stroke="#326ce5" stroke-width="1.5" rx="11" opacity="0.6"/>
  <!-- subtle grid -->
  <line x1="0" y1="60"  x2="900" y2="60"  stroke="#ffffff05" stroke-width="1"/>
  <line x1="0" y1="120" x2="900" y2="120" stroke="#ffffff05" stroke-width="1"/>
  <line x1="300" y1="0" x2="300" y2="180" stroke="#ffffff04" stroke-width="1"/>
  <line x1="600" y1="0" x2="600" y2="180" stroke="#ffffff04" stroke-width="1"/>
  <!-- glow orbs -->
  <circle cx="80"  cy="40"  r="40" fill="#326ce5" opacity="0.06"/>
  <circle cx="820" cy="140" r="50" fill="#00d4ff" opacity="0.05"/>
  <circle cx="450" cy="10"  r="30" fill="#a78bfa" opacity="0.06"/>
  <!-- accent dots -->
  <circle cx="55"  cy="30"  r="3" fill="#326ce5" opacity="0.8"/>
  <circle cx="845" cy="150" r="3" fill="#00d4ff" opacity="0.8"/>
  <circle cx="450" cy="18"  r="2" fill="#a78bfa" opacity="0.7"/>
  <circle cx="110" cy="155" r="2" fill="#326ce5" opacity="0.6"/>
  <circle cx="790" cy="28"  r="2" fill="#00d4ff" opacity="0.6"/>
  <!-- main title -->
  <text font-family="'Segoe UI',Arial,sans-serif" font-size="38" font-weight="800"
        x="450" y="72" text-anchor="middle" fill="url(#tg)">
    &#x2699;&#xFE0F; Kubernetes Pod Troubleshooting
  </text>
  <!-- subtitle -->
  <text font-family="'Courier New',monospace" font-size="15" font-weight="600"
        x="450" y="108" text-anchor="middle" fill="#7dd3fc">
    A Complete Field Guide &#x2014; Every Error, Diagnosed &amp; Fixed
  </text>
  <!-- tag line -->
  <text font-family="'Courier New',monospace" font-size="12"
        x="450" y="135" text-anchor="middle" fill="#64748b">
    3 Status Categories &#xB7; 14 Failure Reasons &#xB7; Real kubectl Commands &#xB7; Production-Ready Fixes
  </text>
  <!-- bottom line -->
  <text font-family="Arial,sans-serif" font-size="11"
        x="450" y="160" text-anchor="middle" fill="#475569">
    &#x1F4D6; From scheduling failures to runtime crashes &#x2014; with real logs and concrete solutions
  </text>
</svg>

<br/><br/>

<!-- BADGE ROW 1 -->
<img src="https://img.shields.io/badge/Kubernetes-Pod_Troubleshooting-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white&labelColor=0d1117"/>
<img src="https://img.shields.io/badge/Categories-3_Status_Types-7c3aed?style=for-the-badge&logoColor=white&labelColor=0d1117"/>
<img src="https://img.shields.io/badge/Failures-14_Root_Causes-ef4444?style=for-the-badge&logoColor=white&labelColor=0d1117"/>
<img src="https://img.shields.io/badge/Commands-Real_kubectl-00d4ff?style=for-the-badge&logo=kubernetes&logoColor=white&labelColor=0d1117"/>

<br/>

<!-- BADGE ROW 2 -->
<img src="https://img.shields.io/badge/Pending-Scheduling_Failures-f59e0b?style=for-the-badge&logoColor=white&labelColor=0d1117"/>
<img src="https://img.shields.io/badge/ImagePullBackOff-Container_Errors-ef4444?style=for-the-badge&logoColor=white&labelColor=0d1117"/>
<img src="https://img.shields.io/badge/CrashLoopBackOff-Runtime_Crashes-dc2626?style=for-the-badge&logoColor=white&labelColor=0d1117"/>
<img src="https://img.shields.io/badge/OOMKilled-Memory_Fixes-8b5cf6?style=for-the-badge&logoColor=white&labelColor=0d1117"/>

<br/><br/>

<!-- INLINE STATS SVG -->
<svg width="900" height="82" viewBox="0 0 900 82" xmlns="http://www.w3.org/2000/svg">
  <rect width="900" height="82" fill="#0d1117" rx="10"/>
  <rect width="898" height="80" x="1" y="1" fill="none" stroke="#1e3a5f" stroke-width="1" rx="9"/>
  <!-- card 1 -->
  <rect x="8"   y="8" width="168" height="66" rx="8" fill="#0d1f35" stroke="#326ce5" stroke-width="1.5"/>
  <text font-family="'Courier New',monospace" font-size="24" font-weight="800" x="92"  y="42" text-anchor="middle" fill="#326ce5">3</text>
  <text font-family="Arial,sans-serif" font-size="11" x="92"  y="60" text-anchor="middle" fill="#7dd3fc">&#x26AA; Status Categories</text>
  <!-- card 2 -->
  <rect x="186" y="8" width="168" height="66" rx="8" fill="#1a0d2e" stroke="#a78bfa" stroke-width="1.5"/>
  <text font-family="'Courier New',monospace" font-size="24" font-weight="800" x="270" y="42" text-anchor="middle" fill="#a78bfa">14</text>
  <text font-family="Arial,sans-serif" font-size="11" x="270" y="60" text-anchor="middle" fill="#c4b5fd">&#x1F50D; Root Cause Fixes</text>
  <!-- card 3 -->
  <rect x="364" y="8" width="168" height="66" rx="8" fill="#0d2218" stroke="#34d399" stroke-width="1.5"/>
  <text font-family="'Courier New',monospace" font-size="18" font-weight="800" x="448" y="42" text-anchor="middle" fill="#34d399">Real Logs</text>
  <text font-family="Arial,sans-serif" font-size="11" x="448" y="60" text-anchor="middle" fill="#6ee7b7">&#x1F4CB; Production Output</text>
  <!-- card 4 -->
  <rect x="542" y="8" width="168" height="66" rx="8" fill="#1c0d0d" stroke="#ef4444" stroke-width="1.5"/>
  <text font-family="'Courier New',monospace" font-size="18" font-weight="800" x="626" y="42" text-anchor="middle" fill="#ef4444">2 AM</text>
  <text font-family="Arial,sans-serif" font-size="11" x="626" y="60" text-anchor="middle" fill="#fca5a5">&#x1F6A8; On-Call Ready</text>
  <!-- card 5 -->
  <rect x="720" y="8" width="172" height="66" rx="8" fill="#0d2218" stroke="#34d399" stroke-width="1.5"/>
  <text font-family="'Courier New',monospace" font-size="18" font-weight="800" x="806" y="42" text-anchor="middle" fill="#34d399">kubectl</text>
  <text font-family="Arial,sans-serif" font-size="11" x="806" y="60" text-anchor="middle" fill="#6ee7b7">&#x26A1; Every Command</text>
</svg>

<br/><br/>

<!-- SOCIAL LINKS -->
<a href="https://medium.com/@narengl2001">
<img src="https://img.shields.io/badge/&#x1F4D6;_Read_Full_Blog_on_Medium-12100E?style=for-the-badge&logo=medium&logoColor=white"/>
</a>
<a href="https://github.com/Narenrohitha">
<img src="https://img.shields.io/badge/GitHub-Narenrohitha-181717?style=for-the-badge&logo=github&logoColor=white&labelColor=0d1117"/>
</a>
<a href="https://www.linkedin.com/in/naren-g-7bb580229/">
<img src="https://img.shields.io/badge/LinkedIn-Naren_G-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0d1117"/>
</a>

<br/><br/>

<img src="https://img.shields.io/github/stars/Narenrohitha/k8s-pod-troubleshooting?style=for-the-badge&logo=github&color=fbbf24&labelColor=0d1117&label=Stars"/>
<img src="https://img.shields.io/github/forks/Narenrohitha/k8s-pod-troubleshooting?style=for-the-badge&logo=github&color=a78bfa&labelColor=0d1117&label=Forks"/>
<img src="https://komarev.com/ghpvc/?username=Narenrohitha-k8s-debug&label=Views&color=326ce5&style=for-the-badge"/>

</div>

---

<div align="center">

## 🗺️ Pod Lifecycle — Where Failures Happen

<!-- LIFECYCLE DIAGRAM — inline SVG -->
<svg width="860" height="130" viewBox="0 0 860 130" xmlns="http://www.w3.org/2000/svg">
  <rect width="860" height="130" fill="#0d1117" rx="10"/>
  <rect width="858" height="128" x="1" y="1" fill="none" stroke="#1e293b" stroke-width="1" rx="9"/>

  <!-- Stage 1: kubectl apply -->
  <rect x="15"  y="30" width="140" height="70" rx="8" fill="#1e293b" stroke="#475569" stroke-width="1.5"/>
  <text font-family="'Courier New',monospace" font-size="11" font-weight="700" x="85"  y="58" text-anchor="middle" fill="#e2e8f0">kubectl apply</text>
  <text font-family="'Courier New',monospace" font-size="10" x="85"  y="74" text-anchor="middle" fill="#64748b">API Server</text>
  <text font-family="'Courier New',monospace" font-size="10" x="85"  y="88" text-anchor="middle" fill="#64748b">accepts spec</text>

  <!-- arrow -->
  <line x1="155" y1="65" x2="185" y2="65" stroke="#475569" stroke-width="1.5" stroke-dasharray="4 2"/>
  <polygon points="181,60 191,65 181,70" fill="#475569"/>

  <!-- Stage 2: Scheduler -->
  <rect x="191" y="30" width="155" height="70" rx="8" fill="#1c1a0d" stroke="#f59e0b" stroke-width="1.5"/>
  <text font-family="'Courier New',monospace" font-size="11" font-weight="700" x="268" y="55" text-anchor="middle" fill="#fcd34d">Scheduler</text>
  <text font-family="'Courier New',monospace" font-size="10" x="268" y="70" text-anchor="middle" fill="#f59e0b">assigns pod</text>
  <text font-family="'Courier New',monospace" font-size="10" x="268" y="84" text-anchor="middle" fill="#f59e0b">to a Node</text>
  <text font-family="Arial,sans-serif" font-size="9"  x="268" y="98" text-anchor="middle" fill="#92400e">&#x26A0; Failures = Pending</text>

  <!-- arrow -->
  <line x1="346" y1="65" x2="376" y2="65" stroke="#475569" stroke-width="1.5" stroke-dasharray="4 2"/>
  <polygon points="372,60 382,65 372,70" fill="#475569"/>

  <!-- Stage 3: kubelet -->
  <rect x="382" y="30" width="175" height="70" rx="8" fill="#1c0d0d" stroke="#ef4444" stroke-width="1.5"/>
  <text font-family="'Courier New',monospace" font-size="11" font-weight="700" x="469" y="55" text-anchor="middle" fill="#fca5a5">kubelet</text>
  <text font-family="'Courier New',monospace" font-size="10" x="469" y="70" text-anchor="middle" fill="#ef4444">pulls image</text>
  <text font-family="'Courier New',monospace" font-size="10" x="469" y="84" text-anchor="middle" fill="#ef4444">creates container</text>
  <text font-family="Arial,sans-serif" font-size="9"  x="469" y="98" text-anchor="middle" fill="#991b1b">&#x26A0; Failures = ErrImagePull</text>

  <!-- arrow -->
  <line x1="557" y1="65" x2="587" y2="65" stroke="#475569" stroke-width="1.5" stroke-dasharray="4 2"/>
  <polygon points="583,60 593,65 583,70" fill="#475569"/>

  <!-- Stage 4: Running -->
  <rect x="593" y="30" width="170" height="70" rx="8" fill="#0d1a0d" stroke="#34d399" stroke-width="1.5"/>
  <text font-family="'Courier New',monospace" font-size="11" font-weight="700" x="678" y="55" text-anchor="middle" fill="#6ee7b7">Container</text>
  <text font-family="'Courier New',monospace" font-size="10" x="678" y="70" text-anchor="middle" fill="#34d399">starts running</text>
  <text font-family="'Courier New',monospace" font-size="10" x="678" y="84" text-anchor="middle" fill="#34d399">&#x2705; Running!</text>
  <text font-family="Arial,sans-serif" font-size="9"  x="678" y="98" text-anchor="middle" fill="#166534">&#x26A0; Crashes = CrashLoop</text>

  <!-- stage label -->
  <text font-family="Arial,sans-serif" font-size="10" x="430" y="120" text-anchor="middle" fill="#334155">Every failure maps to one of these three stages &#x2014; this guide covers all of them</text>
</svg>

</div>

---

<div align="center">

## ⚡ Quick Diagnosis Cheatsheet

</div>

```bash
# See all pods and their status
kubectl get pods -A

# Describe a pod — your FIRST command for any failure
kubectl describe pod <pod-name> -n <namespace>

# Check logs of a running or crashed container
kubectl logs <pod-name> -n <namespace>

# ← THIS IS THE MOST IMPORTANT FLAG
kubectl logs <pod-name> -n <namespace> --previous

# Check node conditions
kubectl describe node <node-name>

# Check events across the namespace (chronological)
kubectl get events -n <namespace> --sort-by='.lastTimestamp'

# Watch pod status in real time
kubectl get pods -w -n <namespace>

# Get all non-running pods across all namespaces
kubectl get pods -A --field-selector=status.phase!=Running
```

---

<div align="center">

## 🗂️ Decision Tree — Follow This First

</div>

```
kubectl get pod <name>
         │
         ├── STATUS: Pending ──────────────────────────────────────────────────┐
         │     └── kubectl describe pod → check Events section                 │
         │           ├── "Insufficient cpu/memory"   → #1  Resources           │
         │           ├── "node affinity/selector"    → #2  Node Affinity       │
         │           ├── "unbound PVC"               → #3  PVC Pending         │
         │           ├── "untolerated taint"         → #4  Taints              │
         │           └── "exceeded quota"            → #5  ResourceQuota       │
         │                                                                      │
         ├── STATUS: ErrImagePull / ImagePullBackOff ────────────────────────┐ │
         │     └── kubectl describe pod → check Events section               │ │
         │           ├── "configmap not found"       → #6  ConfigMap Missing  │ │
         │           ├── "secret not found"          → #7  Secret Missing     │ │
         │           ├── "not found / 404"           → #8  Image tag typo     │ │
         │           └── "401 Unauthorized"          → #8  Pull secret        │ │
         │                                                                    │ │
         └── STATUS: CrashLoopBackOff / Error ──────────────────────────┐   │ │
               └── kubectl logs <pod> --previous                        │   │ │
                     ├── exit code 137 / OOMKilled  → #9  Memory        │   │ │
                     ├── "probe failed"             → #10 Health checks │   │ │
                     ├── Init:CrashLoopBackOff      → #11 Init container│   │ │
                     ├── App exception / panic      → #12 App runtime   │   │ │
                     └── "forbidden" / RBAC error   → #13 RBAC          │   │ │
                                                     └───────────────────┘   │ │
                                                                             │ │
                                                 scroll down for each fix ───┘ ┘
```

---

<div align="center">
<img src="https://img.shields.io/badge/━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━-CATEGORY_1:_Pod_Not_Scheduled_(Pending)-f59e0b?style=for-the-badge&logo=kubernetes&logoColor=white"/>
</div>

<br/>

### `FAILURE 01` — Insufficient Resources
> Status: ![](https://img.shields.io/badge/Pending-f59e0b?style=flat-square) &nbsp; Cause: ![](https://img.shields.io/badge/Not_enough_CPU_or_Memory-ef4444?style=flat-square)

**Diagnosis:**
```bash
kubectl describe pod <pod-name>
# Events:
# Warning  FailedScheduling  0/3 nodes are available:
#   3 Insufficient cpu, 3 Insufficient memory.

kubectl describe nodes | grep -A 5 "Allocated resources"
# Resource    Requests      Limits
# cpu         1850m (92%)   2200m (110%)
# memory      1800Mi (90%)  2400Mi (120%)
```

**Fix — reduce resource requests:**
```yaml
resources:
  requests:
    cpu: "250m"       # was "2000m"
    memory: "256Mi"   # was "4Gi"
  limits:
    cpu: "500m"
    memory: "512Mi"
```

---

### `FAILURE 02` — Node Affinity / Node Selector Mismatch
> Status: ![](https://img.shields.io/badge/Pending-f59e0b?style=flat-square) &nbsp; Cause: ![](https://img.shields.io/badge/No_node_matches_labels-ef4444?style=flat-square)

**Diagnosis:**
```bash
kubectl describe pod <pod-name>
# Warning  FailedScheduling  0/3 nodes are available:
#   3 node(s) didn't match Pod's node affinity/selector.

kubectl get nodes --show-labels
# node-1   Ready   disktype=hdd   ← but pod wants disktype=ssd!
```

**Fix — label a node or fix the selector:**
```bash
# Option A: label the node to match
kubectl label node node-1 disktype=ssd

# Option B: fix the pod spec to match existing labels
```
```yaml
spec:
  nodeSelector:
    disktype: hdd    # matches actual node label

  # OR use nodeAffinity with fallback:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: disktype
            operator: In
            values: [ssd, nvme, hdd]
```

---

### `FAILURE 03` — Unbound PVC (PersistentVolumeClaim Pending)
> Status: ![](https://img.shields.io/badge/Pending-f59e0b?style=flat-square) &nbsp; Cause: ![](https://img.shields.io/badge/No_PV_bound_to_PVC-ef4444?style=flat-square)

**Diagnosis:**
```bash
kubectl get pvc -n <namespace>
# NAME      STATUS    VOLUME   STORAGECLASS   AGE
# my-data   Pending                           10m   ← stuck

kubectl describe pvc my-data
# Warning  ProvisioningFailed  storageclass "fast-ssd" not found
```

**Fix — create a matching PV or StorageClass:**
```yaml
# Static PV
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 5Gi
  accessModes: [ReadWriteOnce]
  storageClassName: standard
  hostPath:
    path: /data/my-pv
---
# Or create missing StorageClass
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: kubernetes.io/aws-ebs
parameters:
  type: gp3
volumeBindingMode: WaitForFirstConsumer
```

---

### `FAILURE 04` — Node Taint / Toleration Missing
> Status: ![](https://img.shields.io/badge/Pending-f59e0b?style=flat-square) &nbsp; Cause: ![](https://img.shields.io/badge/Pod_missing_toleration-ef4444?style=flat-square)

**Diagnosis:**
```bash
kubectl describe pod <pod-name>
# Warning  FailedScheduling  3 node(s) had untolerated taint {dedicated: gpu-only}

kubectl describe node <node-name> | grep Taint
# Taints: dedicated=gpu-only:NoSchedule
```

**Fix — add toleration to pod spec:**
```yaml
spec:
  tolerations:
  - key: "dedicated"
    operator: "Equal"
    value: "gpu-only"
    effect: "NoSchedule"

# For NoExecute taints (also evict running pods):
  - key: "node.kubernetes.io/not-ready"
    operator: "Exists"
    effect: "NoExecute"
    tolerationSeconds: 300

# Remove a taint from a node:
# kubectl taint nodes node-1 dedicated=gpu-only:NoSchedule-
```

---

### `FAILURE 05` — Resource Quota Exceeded
> Status: ![](https://img.shields.io/badge/Pending-f59e0b?style=flat-square) &nbsp; Cause: ![](https://img.shields.io/badge/Namespace_quota_hit-ef4444?style=flat-square)

**Diagnosis:**
```bash
kubectl describe pod <pod-name>
# Error: pods "my-pod" is forbidden: exceeded quota: team-quota,
#   requested: limits.cpu=500m, used: limits.cpu=9500m, limited: limits.cpu=10

kubectl describe resourcequota -n <namespace>
# Resource         Used    Hard
# limits.cpu       9500m   10      ← only 500m left!
# pods             19      20
```

**Fix:**
```yaml
# Increase quota
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-quota
  namespace: production
spec:
  hard:
    pods: "30"
    limits.cpu: "20"
    limits.memory: "32Gi"
```
```bash
# Or clean up completed pods
kubectl delete pods --field-selector=status.phase=Succeeded -n production
```

---

<div align="center">
<img src="https://img.shields.io/badge/━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━-CATEGORY_2:_Container_Creation_Error-ef4444?style=for-the-badge&logo=docker&logoColor=white"/>
</div>

<br/>

### `FAILURE 06` — Missing ConfigMap
> Status: ![](https://img.shields.io/badge/ErrImagePull-ef4444?style=flat-square) &nbsp; Cause: ![](https://img.shields.io/badge/ConfigMap_not_found-ef4444?style=flat-square)

**Diagnosis:**
```bash
kubectl describe pod <pod-name>
# Warning  Failed  Error: configmap "app-config" not found
# OR
# Warning  Failed  couldn't find key DB_HOST in ConfigMap production/app-config

kubectl get configmaps -n <namespace>
```

**Fix:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config          # must match pod spec exactly
  namespace: production     # must be same namespace as pod
data:
  DB_HOST: "postgres.production.svc.cluster.local"
  DB_PORT: "5432"
  LOG_LEVEL: "info"
```
```yaml
# Reference in pod:
spec:
  containers:
  - name: my-app
    envFrom:
    - configMapRef:
        name: app-config    # exact match
    env:
    - name: DATABASE_HOST
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: DB_HOST      # must exist in ConfigMap data
```

---

### `FAILURE 07` — Missing Secret
> Status: ![](https://img.shields.io/badge/ErrImagePull-ef4444?style=flat-square) &nbsp; Cause: ![](https://img.shields.io/badge/Secret_not_found-ef4444?style=flat-square)

**Diagnosis:**
```bash
kubectl describe pod <pod-name>
# Warning  Failed  Error: secret "db-credentials" not found

kubectl get secrets -n <namespace>
```

**Fix:**
```bash
# Create secret imperatively (recommended — keep out of git)
kubectl create secret generic db-credentials \
  --from-literal=username=mydbuser \
  --from-literal=password=S3cr3tP@ssw0rd \
  -n production
```
```yaml
# Reference in pod:
spec:
  containers:
  - name: my-app
    env:
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: password
    volumeMounts:
    - name: secret-vol
      mountPath: /etc/secrets
      readOnly: true
  volumes:
  - name: secret-vol
    secret:
      secretName: db-credentials
```

---

### `FAILURE 08` — ImagePullBackOff
> Status: ![](https://img.shields.io/badge/ImagePullBackOff-ef4444?style=flat-square) &nbsp; Cause: ![](https://img.shields.io/badge/Wrong_image_or_no_pull_secret-ef4444?style=flat-square)

**Diagnosis:**
```bash
kubectl describe pod <pod-name>
# Warning  Failed  Failed to pull image "my-registry.io/myapp:ltest":
#   unexpected status code 401 Unauthorized
# OR
# Warning  Failed  Failed to pull image "myapp:ltest":    ← typo! "latest" → "ltest"
#   rpc error: code = NotFound
```

**Four root causes:**

| Cause | Fix |
|:---:|:---|
| Typo in image name/tag | Check spelling: `myapp:latest` not `myapp:ltest` |
| Private registry, no pull secret | Create `docker-registry` secret |
| Registry unreachable from node | Check network/firewall |
| Image deleted from registry | Re-push the image |

**Fix for private registry:**
```bash
kubectl create secret docker-registry registry-creds \
  --docker-server=my-registry.io \
  --docker-username=my-user \
  --docker-password=my-password \
  -n production
```
```yaml
spec:
  imagePullSecrets:
  - name: registry-creds
  containers:
  - name: my-app
    image: my-registry.io/myapp:v2.1   # correct spelling!
```
```bash
# AWS ECR — tokens expire every 12h:
aws ecr get-login-password --region us-east-1 | \
  kubectl create secret docker-registry ecr-secret \
  --docker-server=<account>.dkr.ecr.us-east-1.amazonaws.com \
  --docker-username=AWS \
  --docker-password-stdin \
  -n production
```

---

<div align="center">
<img src="https://img.shields.io/badge/━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━-CATEGORY_3:_Container_Runtime_Error-dc2626?style=for-the-badge&logo=kubernetes&logoColor=white"/>
</div>

<br/>

### `FAILURE 09` — OOMKilled (Out of Memory)
> Status: ![](https://img.shields.io/badge/CrashLoopBackOff-dc2626?style=flat-square) &nbsp; Exit: ![](https://img.shields.io/badge/137-8b5cf6?style=flat-square)

**Diagnosis:**
```bash
kubectl describe pod <pod-name>
# Last State:  Terminated
#   Reason:    OOMKilled        ← smoking gun
#   Exit Code: 137

kubectl top pod <pod-name>
# NAME     CPU(cores)   MEMORY(bytes)
# my-pod   45m          490Mi         ← near the 512Mi limit!
```

**Fix:**
```yaml
# Option A: increase memory limit
resources:
  requests:
    memory: "512Mi"
  limits:
    memory: "1Gi"    # give it room

# Option B: set JVM heap explicitly
env:
- name: JAVA_OPTS
  value: "-Xms256m -Xmx768m"   # max heap well below container limit
```
```bash
# Profile before deciding:
kubectl exec <pod-name> -- jmap -dump:format=b,file=/tmp/heap.hprof 1
kubectl logs <pod-name> -f --previous   # catch logs before crash
```

---

### `FAILURE 10` — Health Check / Probe Failure
> Status: ![](https://img.shields.io/badge/CrashLoopBackOff-dc2626?style=flat-square) &nbsp; Cause: ![](https://img.shields.io/badge/Liveness_probe_killing_container-ef4444?style=flat-square)

**Diagnosis:**
```bash
kubectl describe pod <pod-name>
# Warning  Unhealthy  Liveness probe failed:
#   Get "http://10.0.1.5:8080/health": connection refused
#
# Warning  Killing  Container failed liveness probe, will be restarted
```

**Fix — tune probe parameters:**
```yaml
spec:
  containers:
  - name: my-app
    livenessProbe:
      httpGet:
        path: /actuator/health    # must be a real endpoint!
        port: 8080
      initialDelaySeconds: 60     # wait 60s before first probe
      periodSeconds: 15
      timeoutSeconds: 5
      failureThreshold: 3

    readinessProbe:
      httpGet:
        path: /actuator/health/readiness
        port: 8080
      initialDelaySeconds: 30
      periodSeconds: 10

    startupProbe:                 # use this for slow-starting apps
      httpGet:
        path: /actuator/health
        port: 8080
      failureThreshold: 30        # 30 × 10s = 5 minutes to start
      periodSeconds: 10
```

**All three probe types:**
```yaml
# HTTP (most common for web apps)
livenessProbe:
  httpGet: { path: /health, port: 8080 }

# TCP (non-HTTP services)
livenessProbe:
  tcpSocket: { port: 5432 }

# Exec (run a command)
livenessProbe:
  exec:
    command: ["/bin/sh", "-c", "redis-cli ping | grep PONG"]
```

---

### `FAILURE 11` — Init Container Failure
> Status: ![](https://img.shields.io/badge/Init:CrashLoopBackOff-dc2626?style=flat-square) &nbsp; Cause: ![](https://img.shields.io/badge/Init_container_exited_non--zero-ef4444?style=flat-square)

**Diagnosis:**
```bash
kubectl get pod <pod-name>
# NAME     READY   STATUS                  RESTARTS   AGE
# my-pod   0/1     Init:CrashLoopBackOff   4          8m

kubectl describe pod <pod-name>
# Init Containers:
#   db-migration:
#     State: Terminated
#     Reason: Error
#     Exit Code: 1

# Get logs from the init container specifically:
kubectl logs <pod-name> -c db-migration
# Error: connection refused to postgres:5432
```

**Fix:**
```yaml
spec:
  initContainers:
  - name: wait-for-db
    image: busybox:1.35
    command:
    - sh
    - -c
    - |
      echo "Waiting for database..."
      until nc -z postgres-service 5432; do
        echo "DB not ready, sleeping..."
        sleep 2
      done
      echo "DB is ready!"

  - name: run-migrations
    image: my-app:latest
    command: ["python", "manage.py", "migrate"]
    env:
    - name: DATABASE_URL
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: url

  containers:
  - name: my-app
    image: my-app:latest
```
```bash
# Debug an init container: temporarily change command to sleep
# Then exec in:
kubectl exec -it <pod-name> -c wait-for-db -- /bin/sh
```

---

### `FAILURE 12` — Application Runtime Error
> Status: ![](https://img.shields.io/badge/CrashLoopBackOff-dc2626?style=flat-square) &nbsp; Cause: ![](https://img.shields.io/badge/App_crashes_on_startup-ef4444?style=flat-square)

**Diagnosis:**
```bash
kubectl logs <pod-name> --previous
# panic: runtime error: nil pointer dereference
# Error: Cannot find module './config'
# java.lang.NullPointerException
# FATAL: role "appuser" does not exist

kubectl describe pod <pod-name>
# Last State: Terminated
#   Exit Code: 1
```

**Exit Code Reference:**

| Exit Code | Meaning |
|:---:|:---|
| `0` | Success (container exited cleanly) |
| `1` | General application error |
| `2` | Misuse of shell built-ins |
| `127` | Command not found |
| `137` | OOMKilled (128 + signal 9) |
| `143` | Graceful termination (128 + signal 15) |

**Common fixes:**
```bash
# Check what env vars are actually set
kubectl exec <pod-name> -- env | sort

# Add a missing env var
kubectl set env deployment/my-app NEW_VAR=value

# Test connectivity from inside the pod
kubectl exec -it <pod-name> -- /bin/sh
# Inside pod:
curl http://my-service:8080/health
nslookup postgres-service
```
```yaml
# Fix wrong command/entrypoint
spec:
  containers:
  - name: my-app
    command: ["node"]
    args: ["server.js"]
```

---

### `FAILURE 13` — RBAC / ServiceAccount Forbidden
> Status: ![](https://img.shields.io/badge/CrashLoopBackOff-dc2626?style=flat-square) &nbsp; Cause: ![](https://img.shields.io/badge/No_permission_to_call_K8s_API-ef4444?style=flat-square)

**Diagnosis:**
```bash
kubectl logs <pod-name>
# Error: pods is forbidden:
#   User "system:serviceaccount:production:default"
#   cannot list resource "pods" in API group "" in namespace "production"
```

**Fix — create ServiceAccount + Role + Binding:**
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-app-sa
  namespace: production
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: production
rules:
- apiGroups: [""]
  resources: ["pods", "services", "configmaps"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["apps"]
  resources: ["deployments"]
  verbs: ["get", "list", "watch", "update", "patch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: pod-reader-binding
  namespace: production
subjects:
- kind: ServiceAccount
  name: my-app-sa
  namespace: production
roleRef:
  kind: Role
  apiGroup: rbac.authorization.k8s.io
  name: pod-reader
---
# Use it in your Deployment
apiVersion: apps/v1
kind: Deployment
spec:
  template:
    spec:
      serviceAccountName: my-app-sa
```
```bash
# Test permissions
kubectl auth can-i list pods \
  --as=system:serviceaccount:production:my-app-sa \
  -n production
# yes ✅
```

---

<div align="center">

## 🔧 Essential One-Liners

</div>

```bash
# Force delete a stuck pod
kubectl delete pod <pod-name> --grace-period=0 --force

# Copy files from a crashed container
kubectl cp <pod-name>:/app/logs/error.log ./error.log

# Port forward to test directly
kubectl port-forward pod/<pod-name> 8080:8080

# Resource usage across all pods
kubectl top pods -A --sort-by=memory

# Describe all non-Running pods at once
kubectl get pods -A | grep -v Running | grep -v Completed | \
  awk '{print $1, $2}' | tail -n +2 | \
  xargs -I {} sh -c 'kubectl describe pod {} 2>/dev/null | grep -A5 Events:'

# Spawn a debug pod with full network tools
kubectl run debug --rm -it --image=nicolaka/netshoot -n <namespace> -- bash

# Get all events sorted by time
kubectl get events -n <namespace> --sort-by='.lastTimestamp' | tail -20

# Check RBAC permissions for a ServiceAccount
kubectl auth can-i --list \
  --as=system:serviceaccount:<namespace>:<sa-name> \
  -n <namespace>
```

---

<div align="center">

## ✅ Summary — All 14 Failures

<!-- SUMMARY TABLE SVG -->
<svg width="860" height="300" viewBox="0 0 860 300" xmlns="http://www.w3.org/2000/svg">
  <rect width="860" height="300" fill="#0d1117" rx="10"/>
  <rect width="858" height="298" x="1" y="1" fill="none" stroke="#1e293b" stroke-width="1" rx="9"/>

  <!-- CATEGORY 1 header -->
  <rect x="10" y="10" width="258" height="26" rx="6" fill="#1c1a0d" stroke="#f59e0b" stroke-width="1"/>
  <text font-family="Arial,sans-serif" font-size="11" font-weight="700" x="139" y="27" text-anchor="middle" fill="#fcd34d">CATEGORY 1: Pending</text>

  <!-- cat 1 items -->
  <text font-family="'Courier New',monospace" font-size="10" x="20"  y="52"  fill="#94a3b8">#01</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="45"  y="52"  fill="#e2e8f0">Insufficient Resources</text>
  <text font-family="'Courier New',monospace" font-size="9"  x="200" y="52"  fill="#f59e0b">reduce requests</text>

  <text font-family="'Courier New',monospace" font-size="10" x="20"  y="68"  fill="#94a3b8">#02</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="45"  y="68"  fill="#e2e8f0">Node Affinity Mismatch</text>
  <text font-family="'Courier New',monospace" font-size="9"  x="200" y="68"  fill="#f59e0b">label node / fix selector</text>

  <text font-family="'Courier New',monospace" font-size="10" x="20"  y="84"  fill="#94a3b8">#03</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="45"  y="84"  fill="#e2e8f0">PVC Pending</text>
  <text font-family="'Courier New',monospace" font-size="9"  x="200" y="84"  fill="#f59e0b">create PV / StorageClass</text>

  <text font-family="'Courier New',monospace" font-size="10" x="20"  y="100" fill="#94a3b8">#04</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="45"  y="100" fill="#e2e8f0">Taint / Toleration Missing</text>
  <text font-family="'Courier New',monospace" font-size="9"  x="200" y="100" fill="#f59e0b">add toleration</text>

  <text font-family="'Courier New',monospace" font-size="10" x="20"  y="116" fill="#94a3b8">#05</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="45"  y="116" fill="#e2e8f0">ResourceQuota Exceeded</text>
  <text font-family="'Courier New',monospace" font-size="9"  x="200" y="116" fill="#f59e0b">increase quota / clean up</text>

  <!-- CATEGORY 2 header -->
  <rect x="294" y="10" width="268" height="26" rx="6" fill="#1c0d0d" stroke="#ef4444" stroke-width="1"/>
  <text font-family="Arial,sans-serif" font-size="11" font-weight="700" x="428" y="27" text-anchor="middle" fill="#fca5a5">CATEGORY 2: Image/Create Err</text>

  <text font-family="'Courier New',monospace" font-size="10" x="304" y="52"  fill="#94a3b8">#06</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="329" y="52"  fill="#e2e8f0">ConfigMap Missing</text>
  <text font-family="'Courier New',monospace" font-size="9"  x="460" y="52"  fill="#ef4444">create ConfigMap</text>

  <text font-family="'Courier New',monospace" font-size="10" x="304" y="68"  fill="#94a3b8">#07</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="329" y="68"  fill="#e2e8f0">Secret Missing</text>
  <text font-family="'Courier New',monospace" font-size="9"  x="460" y="68"  fill="#ef4444">create Secret</text>

  <text font-family="'Courier New',monospace" font-size="10" x="304" y="84"  fill="#94a3b8">#08</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="329" y="84"  fill="#e2e8f0">ImagePullBackOff</text>
  <text font-family="'Courier New',monospace" font-size="9"  x="460" y="84"  fill="#ef4444">fix tag / add pull secret</text>

  <!-- CATEGORY 3 header -->
  <rect x="578" y="10" width="272" height="26" rx="6" fill="#1c0d0d" stroke="#dc2626" stroke-width="1"/>
  <text font-family="Arial,sans-serif" font-size="11" font-weight="700" x="714" y="27" text-anchor="middle" fill="#fca5a5">CATEGORY 3: CrashLoopBackOff</text>

  <text font-family="'Courier New',monospace" font-size="10" x="588" y="52"  fill="#94a3b8">#09</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="613" y="52"  fill="#e2e8f0">OOMKilled (exit 137)</text>
  <text font-family="'Courier New',monospace" font-size="9"  x="750" y="52"  fill="#dc2626">raise memory limit</text>

  <text font-family="'Courier New',monospace" font-size="10" x="588" y="68"  fill="#94a3b8">#10</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="613" y="68"  fill="#e2e8f0">Health Check Failure</text>
  <text font-family="'Courier New',monospace" font-size="9"  x="750" y="68"  fill="#dc2626">tune probe delays</text>

  <text font-family="'Courier New',monospace" font-size="10" x="588" y="84"  fill="#94a3b8">#11</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="613" y="84"  fill="#e2e8f0">Init Container Fails</text>
  <text font-family="'Courier New',monospace" font-size="9"  x="750" y="84"  fill="#dc2626">fix init command</text>

  <text font-family="'Courier New',monospace" font-size="10" x="588" y="100" fill="#94a3b8">#12</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="613" y="100" fill="#e2e8f0">App Runtime Error</text>
  <text font-family="'Courier New',monospace" font-size="9"  x="750" y="100" fill="#dc2626">check logs --previous</text>

  <text font-family="'Courier New',monospace" font-size="10" x="588" y="116" fill="#94a3b8">#13</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="613" y="116" fill="#e2e8f0">RBAC Forbidden</text>
  <text font-family="'Courier New',monospace" font-size="9"  x="750" y="116" fill="#dc2626">create SA + Role + Binding</text>

  <!-- divider -->
  <line x1="10" y1="132" x2="850" y2="132" stroke="#1e293b" stroke-width="1"/>

  <!-- golden rules -->
  <text font-family="Arial,sans-serif" font-size="12" font-weight="700" x="430" y="154" text-anchor="middle" fill="#fcd34d">&#x1F4A1; The 5 Rules That Prevent 90% of These Failures</text>

  <text font-family="'Courier New',monospace" font-size="10" x="30" y="176" fill="#34d399">01.</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="55" y="176" fill="#e2e8f0">Always check</text>
  <text font-family="'Courier New',monospace" font-size="10" x="152" y="176" fill="#00d4ff">kubectl describe pod</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="335" y="176" fill="#e2e8f0">first — events tell you everything</text>

  <text font-family="'Courier New',monospace" font-size="10" x="30" y="196" fill="#34d399">02.</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="55" y="196" fill="#e2e8f0">For crashes, use</text>
  <text font-family="'Courier New',monospace" font-size="10" x="171" y="196" fill="#00d4ff">kubectl logs --previous</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="360" y="196" fill="#e2e8f0">— logs the container printed before dying</text>

  <text font-family="'Courier New',monospace" font-size="10" x="30" y="216" fill="#34d399">03.</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="55" y="216" fill="#e2e8f0">Use</text>
  <text font-family="'Courier New',monospace" font-size="10" x="85"  y="216" fill="#00d4ff">startupProbe</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="190" y="216" fill="#e2e8f0">for slow apps, not a large</text>
  <text font-family="'Courier New',monospace" font-size="10" x="388" y="216" fill="#00d4ff">initialDelaySeconds</text>

  <text font-family="'Courier New',monospace" font-size="10" x="30" y="236" fill="#34d399">04.</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="55" y="236" fill="#e2e8f0">Resource</text>
  <text font-family="'Courier New',monospace" font-size="10" x="133" y="236" fill="#00d4ff">requests</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="202" y="236" fill="#e2e8f0">are used for scheduling;</text>
  <text font-family="'Courier New',monospace" font-size="10" x="393" y="236" fill="#00d4ff">limits</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="437" y="236" fill="#e2e8f0">are the safety net — set both accurately</text>

  <text font-family="'Courier New',monospace" font-size="10" x="30" y="256" fill="#34d399">05.</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="55" y="256" fill="#e2e8f0">Namespace matters everywhere — missing ConfigMaps/Secrets are often in the right cluster,</text>
  <text font-family="Arial,sans-serif"        font-size="10" x="55" y="270" fill="#e2e8f0">wrong namespace. Always verify with</text>
  <text font-family="'Courier New',monospace" font-size="10" x="271" y="270" fill="#00d4ff">-n &lt;namespace&gt;</text>

  <!-- bottom message -->
  <text font-family="Arial,sans-serif" font-size="11" font-style="italic" x="430" y="292" text-anchor="middle" fill="#475569">Kubernetes doesn't fail silently — it always leaves a trail. Start with describe, follow the events, chase the logs.</text>
</svg>

</div>

---

<div align="center">

## 📚 More by Naren

| Article | Tags |
|:---|:---:|
| [**🔧 K8s Pod Troubleshooting**](https://medium.com/@narengl2001) — *this guide* | ![](https://img.shields.io/badge/-kubectl-326CE5?style=flat-square) ![](https://img.shields.io/badge/-Debug-ef4444?style=flat-square) |
| [**☸️ Kubernetes + ELK Stack on Ubuntu 24.04**](https://medium.com/@narengl2001) | ![](https://img.shields.io/badge/-K8s-326CE5?style=flat-square) ![](https://img.shields.io/badge/-ELK-005571?style=flat-square) |
| [**📋 50 K8s Interview Questions + 24 Scenarios**](https://medium.com/@narengl2001) | ![](https://img.shields.io/badge/-Interview-fbbf24?style=flat-square) |
| [**🚀 WordPress 5-Server Infra + Monitoring**](https://medium.com/@narengl2001) | ![](https://img.shields.io/badge/-Nginx-009639?style=flat-square) ![](https://img.shields.io/badge/-Grafana-F46800?style=flat-square) |

<br/>

[![Medium](https://img.shields.io/badge/Follow_on_Medium-12100E?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@narengl2001)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/naren-g-7bb580229/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Narenrohitha)

<br/>

*⭐ Bookmark this — you'll need it at 2 AM when a pod refuses to start.*

</div>
