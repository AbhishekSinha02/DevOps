# Kubernetes & AKS — How-To Reference
> Level: Intermediate → Advanced | Blind spots marked with ⚠️

---

## Probes — The Most Missed Topic

---

### ⚠️ How liveness, readiness, and startup probes differ

```yaml
containers:
  - name: myapp
    image: myapp:latest
    
    # STARTUP PROBE: runs first, until it succeeds or failureThreshold reached
    # Purpose: give slow-starting apps time to boot without liveness killing them
    startupProbe:
      httpGet:
        path: /health/startup
        port: 8080
      failureThreshold: 30     # 30 × periodSeconds = 5 minutes max startup time
      periodSeconds: 10
    
    # READINESS PROBE: app is alive but not ready for traffic (runs throughout lifetime)
    # Failure: pod removed from Service endpoints (no traffic sent), NOT restarted
    readinessProbe:
      httpGet:
        path: /health/ready
        port: 8080
      initialDelaySeconds: 5   # wait before first check
      periodSeconds: 10
      failureThreshold: 3      # 3 failures → marked not-ready
      successThreshold: 1      # 1 success → marked ready again
    
    # LIVENESS PROBE: is the app still alive? (runs throughout lifetime)
    # Failure: pod RESTARTED (container killed and recreated)
    livenessProbe:
      httpGet:
        path: /health/live
        port: 8080
      initialDelaySeconds: 30  # MUST be > startup time (or use startupProbe)
      periodSeconds: 20
      failureThreshold: 3
      timeoutSeconds: 5        # how long to wait for response
```

**The mental model:**
```
Startup probe passes → [liveness + readiness probes start running in parallel]
                          │                        │
                     Fails → Pod RESTARTED    Fails → Pod removed from LB
                                               (stays running, just no traffic)
```

---

### ⚠️ Why liveness probes cause cascading failures

```yaml
# DANGEROUS liveness probe — checks a dependency (DB):
livenessProbe:
  httpGet:
    path: /health/deep   # this endpoint checks DB connectivity
    port: 8080

# If DB goes down:
# 1. All pods fail liveness → all pods restart simultaneously
# 2. App restarts don't fix DB → pods restart again
# 3. CrashLoopBackOff for all pods
# 4. DB comes back → all pods restart one more time to reconnect
# Net result: complete outage during DB hiccup

# CORRECT: liveness only checks if the process is alive
livenessProbe:
  httpGet:
    path: /health/live   # returns 200 as long as process is running
    port: 8080

# Use readiness for dependency checks:
readinessProbe:
  httpGet:
    path: /health/ready  # checks DB, redis, etc.
    port: 8080
# Failure: pod removed from LB (no traffic), but NOT restarted
```

---

## Pod Disruption Budgets (PDB)

---

### ⚠️ How PDB prevents too many pods going down at once

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: myapp-pdb
spec:
  # Choose ONE of:
  minAvailable: 2          # at least 2 pods must remain up during disruption
  # OR
  maxUnavailable: "25%"    # at most 25% of pods can be unavailable at once
  
  selector:
    matchLabels:
      app: myapp

# Disruptions PDB applies to: node drain, node upgrade, HPA scale-down
# Disruptions PDB does NOT apply to: pod crashes, OOM kills, hardware failures
```

---

### How node upgrades interact with PDB

```
Cluster upgrade process:
  1. Cordon node (no new pods scheduled)
  2. Drain node (evict all pods)
     ↕ Pod eviction respects PDB
     ↕ If evicting would violate PDB → eviction BLOCKED until other pods come up
  3. Upgrade node OS/kubelet
  4. Uncordon node

PDB math:
  replicas = 4, maxUnavailable = 1
  Upgrade starts, pod 1 evicted → 3 remaining (OK, 1 unavailable ≤ 1)
  New pod 1 starts on upgraded node
  Pod 2 evicted → 3 remaining (OK)
  ...
  
  If pod fails to start on upgraded node:
  → Only 3 running, evicting pod 2 would leave 2 = 2 unavailable > 1
  → Drain BLOCKED ← AKS upgrade stalls here until issue resolved
```

---

## Autoscaling

---

### ⚠️ How HPA (Horizontal Pod Autoscaler) works

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: myapp-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  minReplicas: 2
  maxReplicas: 20
  metrics:
    # CPU: scale when avg CPU > 70%
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    # Memory: scale when avg memory > 80%
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
    # Custom metric (from Prometheus via KEDA or custom metrics adapter)
    - type: External
      external:
        metric:
          name: queue_messages_ready
          selector:
            matchLabels:
              queue: "orders"
        target:
          type: AverageValue
          averageValue: "30"   # scale up when >30 messages per pod

  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300   # wait 5 min before scaling down
      policies:
        - type: Percent
          value: 10
          periodSeconds: 60    # scale down max 10% per minute (gradual)
    scaleUp:
      stabilizationWindowSeconds: 0     # scale up immediately
      policies:
        - type: Percent
          value: 100
          periodSeconds: 15    # can double in 15 seconds (fast scale up)
```

---

### ⚠️ How VPA (Vertical Pod Autoscaler) differs from HPA

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: myapp-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  updatePolicy:
    updateMode: "Off"      # Recommend only, don't auto-apply (safest to start)
    # "Auto" → evicts and restarts pods with new resource settings
    # "Initial" → only sets resources on new pods
    # "Off" → only provides recommendations (check with kubectl describe vpa)
  resourcePolicy:
    containerPolicies:
      - containerName: myapp
        minAllowed:
          cpu: 100m
          memory: 128Mi
        maxAllowed:
          cpu: "2"
          memory: 4Gi
        controlledResources: ["cpu", "memory"]

# ⚠️ VPA and HPA should NOT both control CPU/memory simultaneously
# Use HPA for CPU/memory → VPA for off-hours right-sizing only
# Or use HPA for CPU + VPA for memory only
```

---

### How KEDA enables event-driven autoscaling

```yaml
# KEDA: Kubernetes-based Event Driven Autoscaling
# Scales deployments to 0 when no events, up to max when events queue

apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: worker-scaledobject
spec:
  scaleTargetRef:
    name: order-worker
  minReplicaCount: 0          # can scale to 0 (no idle cost)
  maxReplicaCount: 50
  triggers:
    - type: azure-servicebus
      metadata:
        queueName: orders
        namespace: myservicebus
        messageCount: "5"     # scale up when >5 messages per replica
      authenticationRef:
        name: keda-servicebus-auth

# Scale objects:
# azure-servicebus, azure-storage-queue, rabbitmq, kafka, redis,
# prometheus, datadog, mysql, postgresql, and 50+ others
```

---

## Pod Scheduling

---

### ⚠️ How node affinity vs pod affinity differs

```yaml
spec:
  affinity:
    # NODE AFFINITY: schedule pod on nodes matching labels
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:    # hard requirement
        nodeSelectorTerms:
          - matchExpressions:
              - key: kubernetes.io/arch
                operator: In
                values: [amd64]
      preferredDuringSchedulingIgnoredDuringExecution:  # soft preference
        - weight: 100
          preference:
            matchExpressions:
              - key: topology.kubernetes.io/zone
                operator: In
                values: ["eastus-1"]

    # POD AFFINITY: schedule near other pods (same node/zone)
    podAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            labelSelector:
              matchLabels:
                app: cache        # run near cache pods (low latency)
            topologyKey: kubernetes.io/hostname

    # POD ANTI-AFFINITY: spread pods across nodes/zones (HA)
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchLabels:
              app: myapp
          topologyKey: kubernetes.io/hostname   # never two myapp pods on same node
```

---

### ⚠️ How `topologySpreadConstraints` replaces anti-affinity for spreading

```yaml
spec:
  topologySpreadConstraints:
    # Spread across zones: max 1 pod difference between any two zones
    - maxSkew: 1
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: DoNotSchedule   # or ScheduleAnyway
      labelSelector:
        matchLabels:
          app: myapp
    
    # Spread across nodes within each zone
    - maxSkew: 1
      topologyKey: kubernetes.io/hostname
      whenUnsatisfiable: ScheduleAnyway  # best effort, not hard
      labelSelector:
        matchLabels:
          app: myapp

# Advantage over anti-affinity:
# topologySpreadConstraints handles uneven zone sizes gracefully
# Anti-affinity: if zone has only 1 node, can't place more pods there
# TSC: allows 1 extra pod skew when zone imbalance is unavoidable
```

---

### How taints and tolerations work

```yaml
# Node taint (applied via kubectl or AKS node pool config):
# kubectl taint nodes node1 dedicated=gpu:NoSchedule
# kubectl taint nodes node1 maintenance:NoExecute  ← evicts existing pods

# In node pool (Terraform):
resource "azurerm_kubernetes_cluster_node_pool" "gpu" {
  node_taints = ["dedicated=gpu:NoSchedule"]
}

# Pod toleration: allow scheduling on tainted nodes
spec:
  tolerations:
    - key: "dedicated"
      operator: "Equal"
      value: "gpu"
      effect: "NoSchedule"    # pod CAN be scheduled here (but others can't)
    - key: "maintenance"
      operator: "Exists"
      effect: "NoExecute"
      tolerationSeconds: 300  # pod evicted after 300s if maintenance taint applied
```

---

## Resource Management

---

### ⚠️ How requests vs limits cause actual problems

```yaml
containers:
  - name: myapp
    resources:
      requests:
        cpu: "250m"      # guaranteed minimum — used for SCHEDULING
        memory: "256Mi"  # guaranteed minimum
      limits:
        cpu: "1000m"     # max allowed
        memory: "512Mi"  # max allowed — exceed this → OOMKilled

# CPU throttling (requests < limits):
# - CPU usage above request but below limit → throttled (slowed) not killed
# - CPU usage at request but node is busy → still throttled
# - NO kill for CPU — only throttling

# Memory OOM:
# - Memory usage exceeds limit → container KILLED (OOMKilled)
# - No throttling for memory — hard limit

# ⚠️ GOTCHA: No requests set → pod scheduled anywhere, gets no CPU guarantee
# ⚠️ GOTCHA: No limits set → pod can consume all node resources (noisy neighbor)
# ⚠️ GOTCHA: memory limit = memory request → Guaranteed QoS class (best for prod)
```

---

### How QoS classes affect pod eviction order

```
QoS Hierarchy (evicted first when node is memory-pressured):

1. BestEffort     NO requests or limits defined
   → Evicted first

2. Burstable      Requests defined but requests ≠ limits
   → Evicted second (higher-priority burstable evicted last)

3. Guaranteed     requests = limits (both CPU and memory)
   → Evicted last (only under extreme pressure)

# Production critical pods: always set requests == limits
# Background workers: can use Burstable
# Batch jobs: can be BestEffort (they'll be killed and retry)
```

---

## Kubernetes RBAC

---

### ⚠️ How ClusterRole vs Role and ClusterRoleBinding vs RoleBinding differ

```yaml
# Role: namespaced — permissions within ONE namespace
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: myapp         # scoped to this namespace
  name: pod-reader
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]

# ClusterRole: cluster-wide — permissions across ALL namespaces
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-viewer
rules:
  - apiGroups: [""]
    resources: ["nodes"]
    verbs: ["get", "list"]

# RoleBinding: binds Role OR ClusterRole to subjects, within ONE namespace
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  namespace: myapp
  name: read-pods
subjects:
  - kind: User
    name: "developer@company.com"
  - kind: ServiceAccount
    name: ci-pipeline
    namespace: myapp
roleRef:
  kind: Role          # or ClusterRole (used in a specific namespace)
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io

# ClusterRoleBinding: binds ClusterRole to subjects, cluster-wide
# ⚠️ Binding a ClusterRole via ClusterRoleBinding gives permission EVERYWHERE
```

---

### How to give a pipeline service account deploy permissions

```yaml
# 1. Create a ServiceAccount for CI
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ci-deployer
  namespace: myapp

---
# 2. Create a Role for deployment operations
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: myapp
  name: deployer
rules:
  - apiGroups: ["apps"]
    resources: ["deployments", "replicasets"]
    verbs: ["get", "list", "create", "update", "patch"]
  - apiGroups: [""]
    resources: ["services", "configmaps", "secrets"]
    verbs: ["get", "list", "create", "update", "patch"]
  - apiGroups: ["networking.k8s.io"]
    resources: ["ingresses"]
    verbs: ["get", "list", "create", "update", "patch"]

---
# 3. Bind the Role to the ServiceAccount
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  namespace: myapp
  name: ci-deployer-binding
subjects:
  - kind: ServiceAccount
    name: ci-deployer
    namespace: myapp
roleRef:
  kind: Role
  name: deployer
  apiGroup: rbac.authorization.k8s.io
```

---

## Workload Identity (AKS)

---

### ⚠️ How AKS Workload Identity replaces pod-managed-identity

```yaml
# OLD: aad-pod-identity (deprecated) — labels on pod
metadata:
  labels:
    aadpodidbinding: my-identity

# NEW: Workload Identity (federated credentials)
# 1. AKS cluster must have OIDC issuer enabled:
# az aks update --enable-oidc-issuer --enable-workload-identity

# 2. Create User-Assigned Managed Identity (Terraform):
resource "azurerm_user_assigned_identity" "app" {
  name                = "id-myapp"
  resource_group_name = var.resource_group_name
  location            = var.location
}

# 3. Create federated credential:
resource "azurerm_federated_identity_credential" "app" {
  name                = "myapp-k8s-federated"
  resource_group_name = var.resource_group_name
  parent_id           = azurerm_user_assigned_identity.app.id
  audience            = ["api://AzureADTokenExchange"]
  issuer              = azurerm_kubernetes_cluster.main.oidc_issuer_url
  subject             = "system:serviceaccount:myapp:myapp-sa"  # k8s SA
}
```

```yaml
# 4. Annotate Kubernetes ServiceAccount:
apiVersion: v1
kind: ServiceAccount
metadata:
  name: myapp-sa
  namespace: myapp
  annotations:
    azure.workload.identity/client-id: "abc-123-..."  # Managed Identity client ID

# 5. Label Pod to use workload identity:
spec:
  serviceAccountName: myapp-sa
  labels:
    azure.workload.identity/use: "true"

# 6. App code uses DefaultAzureCredential — no secrets needed!
# credential = DefaultAzureCredential()
# The OIDC token exchange happens automatically
```

---

## Init Containers, Sidecars, Ephemeral Containers

---

### ⚠️ How init containers differ from regular containers

```yaml
spec:
  initContainers:
    # Init containers run SEQUENTIALLY, BEFORE app containers start
    # App containers don't start until ALL init containers succeed
    
    - name: wait-for-db
      image: busybox
      command: ['sh', '-c', 'until nc -z postgres-svc 5432; do sleep 2; done']
    
    - name: run-migrations
      image: myapp-migrations:latest
      env:
        - name: DB_URL
          valueFrom: { secretKeyRef: { name: db-creds, key: url } }
      command: ['python', 'manage.py', 'migrate']

  containers:
    - name: myapp
      image: myapp:latest
      # Starts only AFTER both init containers succeed
```

---

### ⚠️ How sidecar vs init containers differ

```
Init containers:    run BEFORE app → exits → app starts
Sidecar containers: run ALONGSIDE app → both live together

Common sidecars:
  - Istio envoy proxy: intercepts all network traffic
  - Fluentd/Filebeat: tail app logs, forward to Elasticsearch
  - Vault Agent: fetch secrets from Vault, write to shared volume
  - Cloud SQL Proxy: proxy DB connections (no direct DB exposure)
  - OTel Collector: collect traces/metrics from app
```

```yaml
containers:
  - name: myapp
    image: myapp:latest
    volumeMounts:
      - name: logs
        mountPath: /var/log/app

  - name: log-forwarder    # sidecar
    image: fluent/fluentd:latest
    volumeMounts:
      - name: logs
        mountPath: /var/log/app    # shares volume with main container

volumes:
  - name: logs
    emptyDir: {}
```

---

### How ephemeral containers enable live debugging

```bash
# Ephemeral containers: added to running pods for debugging
# They don't appear in pod spec — added at runtime only

# Add a debug container to a running pod:
kubectl debug -it myapp-pod-xyz \
  --image=busybox \
  --target=myapp \
  --namespace=myapp
# Shares process namespace with myapp container

# Debug a distroless/scratch image (no shell):
kubectl debug -it myapp-pod-xyz \
  --image=ubuntu \
  --share-processes \
  --copy-to=myapp-debug    # creates a NEW pod copy with your debug container
```

---

## ConfigMaps and Secrets

---

### ⚠️ How to use ConfigMaps as environment variables vs mounted files

```yaml
# As environment variables:
spec:
  containers:
    - env:
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: myapp-config
              key: log_level
      envFrom:
        - configMapRef:
            name: myapp-config   # all keys become env vars

# As mounted files:
  volumes:
    - name: config-volume
      configMap:
        name: myapp-config
  containers:
    - volumeMounts:
        - name: config-volume
          mountPath: /etc/config
          # /etc/config/log_level, /etc/config/db_host etc.
          # ⚠️ HOT RELOAD: mounted configmaps update in ~1min without restart
          # env vars from configmap: require pod restart to update
```

---

### ⚠️ How Kubernetes Secrets are NOT actually secret by default

```
Default state:
  - Stored as base64-encoded (NOT encrypted) in etcd
  - Accessible to anyone with get/list Secret RBAC permission
  - Visible in plain text to cluster admins

Better practices:
  1. Enable etcd encryption at rest (AKS: enabled by default)
  2. Use Azure Key Vault CSI driver (secrets fetched from KV at mount time)
  3. Use Workload Identity + SDK (app reads KV directly, no K8s secrets)
  4. Audit: who has 'get secrets' in production namespace?
```

```yaml
# Azure Key Vault CSI Driver:
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: azure-keyvault-secrets
spec:
  provider: azure
  parameters:
    usePodIdentity: "false"
    clientID: "abc-123"            # workload identity client ID
    keyvaultName: "kv-myapp-prod"
    tenantId: "tenant-abc"
    objects: |
      array:
        - |
          objectName: db-password
          objectType: secret
  secretObjects:
    - secretName: db-secret        # creates a K8s Secret from KV secret
      type: Opaque
      data:
        - objectName: db-password
          key: password
```

---

*Next: `07_security_iam_howto.md`*
