# `SKILL.md` — Homelab Kubernetes Admin (kubeadm · ROCm · Knative · CKAD)

> **Scope:** From `kubectl get nodes` to a confirmed `/v1/models` response.
> Does **not** cover VFIO internals, Proxmox, gaming VM arbitration, or Grafana.
> **Small-model proof:** Every instruction is written as a direct imperative command or decision. No assumed context. No dangling variables. No inline YAML blocks — manifests are referenced by filename only and generated on demand using `kubectl --dry-run=client -o yaml`.

---

## Table of Contents

1. [Cluster Identity](#1-cluster-identity)
2. [Core Principles](#2-core-principles)
3. [Port Convention](#3-port-convention)
4. [Kubernetes Admin Core Skills](#4-kubernetes-admin-core-skills)
5. [Prerequisites & One-Time Setup](#5-prerequisites--one-time-setup)
6. [Manifest Authoring Rules](#6-manifest-authoring-rules)
7. [Full Deploy Sequence](#7-full-deploy-sequence)
8. [Daily Startup Sequence](#8-daily-startup-sequence)
9. [Serverless Architecture](#9-serverless-architecture)
10. [GPU Workload Requirements](#10-gpu-workload-requirements)
11. [Model Loader API](#11-model-loader-api)
12. [Chat Template Rules](#12-chat-template-rules)
13. [ConfigMap Reference](#13-configmap-reference)
14. [Networking](#14-networking)
15. [Rolling Updates & Model Switches](#15-rolling-updates--model-switches)
16. [Disk Management](#16-disk-management)
17. [Troubleshooting Playbook](#17-troubleshooting-playbook)
18. [CKAD Practice Checklist](#18-ckad-practice-checklist)
19. [Rolling Out New Services](#19-rolling-out-new-services)
20. [Gaming / VFIO GPU Handover](#20-gaming--vfio-gpu-handover)
21. [Key Files Reference](#21-key-files-reference)

---

## 1. Cluster Identity

| Property | Value |
|----------|-------|
| Bootstrap | `kubeadm init` — bare-metal Ubuntu, CKAD-compliant |
| Node count | Single node — control-plane taint removed |
| Primary namespace | `homelab` |
| CNI | Flannel or Calico (chosen at init time) |
| Container runtime | `containerd` |
| GPU | AMD RX 6800 · ROCm · `HSA_OVERRIDE_GFX_VERSION=10.3.0` |
| Serverless layer | Knative Serving + Kourier ingress |
| Inference service | llama.cpp · image `ghcr.io/ggml-org/llama.cpp:server-rocm` · port `55262` |
| Model loader | FastAPI · image `model-loader:1.0.1` · port `5623` |
| Storage | `/mnt/models` hostPath → `models-pvc` · 50Gi · `storageClassName: manual` |
| Context window default | `32768` — always a power of 2. Never use `34359` or other non-standard values. |
| Key manifests | `main.yaml`, `llamacpp-serverless.yaml`, `llamacpp-deploy.yaml`, `model-loader.yaml` |

---

## 2. Core Principles

**1 — Single-instance everything.**
This is a personal PC server. Never set `replicas` above `1` unless the user explicitly requests it. Prefer standalone Pods over Deployments for GPU workloads — an evicted Pod stays dead and does not loop-respawn on a low-disk node.

**2 — Serverless-first.**
`llamacpp-serverless.yaml` (Knative `Service`, `minScale: 0`) is always the preferred deployment. The pod scales to zero after 20 minutes idle. It also releases the GPU before the gaming VM claims the device. Use `llamacpp-deploy.yaml` only when Knative is unavailable or you need persistent networking that survives idle timeout.

**3 — CKAD standards.**
Always generate manifests imperatively with `--dry-run=client -o yaml`, edit the output, then validate with `--dry-run=client` before applying. Use `ConfigMap` and `Secret` for all configuration. Always set `resources.limits` on GPU pods.

**4 — Comment, never delete.**
When decommissioning any block in a shared manifest file, comment it out. Do not remove lines from `main.yaml` or any shared infrastructure file.

**5 — Model loader owns `/models`.**
Never write GGUF files directly to the host path. Always POST to `/load` on port `5623`. The loader handles all download logic and atomic symlink activation.

**6 — No hardcoded YAML in this document.**
Manifests are maintained as files in the project directory. This skill references them by name. To see or edit a manifest, open the file. To generate a new one, use `kubectl --dry-run=client -o yaml` (see Section 6).

---

## 3. Port Convention

| Service | Port | NodePort | Mnemonic |
|---------|------|----------|----------|
| llama-server / Kourier | `55262` | `30262` | L-L-A-M-A |
| model-loader | `5623` | `30623` | L-O-A-D |
| OpenWebUI | `6984` | `30984` | O-W-U-I |
| ComfyUI | `26639` | `32639` | C-O-M-F-Y |

**Rule:** NodePort = `30000` prefix + last four digits of the service port. Derive all new service ports from the dial-pad spelling of the service name.

---

## 4. Kubernetes Admin Core Skills

This section is the foundational reference layer. Every operation in later sections builds on these primitives.

### 4.1 Cluster Inspection

```bash
# Node health and roles
kubectl get nodes -o wide

# All system pods (check CNI, CoreDNS, device plugin are Running)
kubectl get pods -A

# Detailed node diagnostics — capacity, allocatable resources, taints, conditions
kubectl describe node homelab-node

# Cluster version
kubectl version --short

# API resources available in this cluster (useful for CKAD exam)
kubectl api-resources

# Current context and config
kubectl config view
kubectl config current-context
```

### 4.2 Namespace Operations

```bash
# List all namespaces
kubectl get namespaces

# Set a default namespace so you don't append -n homelab to every command
kubectl config set-context --current --namespace=homelab

# Create a namespace imperatively
kubectl create namespace homelab --dry-run=client -o yaml | kubectl apply -f -

# Delete a namespace and wait for full termination
kubectl delete namespace homelab
kubectl get namespace homelab   # repeat until "not found"
```

### 4.3 Pod Lifecycle

```bash
# List pods with node placement and IP
kubectl get pods -n homelab -o wide

# Watch pods in real time
kubectl get pods -n homelab -w

# Full pod detail — events, volumes, resource limits, probe status
kubectl describe pod <pod-name> -n homelab

# Logs — live follow
kubectl logs <pod-name> -n homelab -f

# Logs — previous crashed container
kubectl logs <pod-name> -n homelab --previous

# Logs — specific container inside a pod
kubectl logs <pod-name> -c <container-name> -n homelab

# Execute a command inside a running pod
kubectl exec -it <pod-name> -n homelab -- /bin/sh

# Delete a pod (Deployment will recreate it; standalone Pod will not)
kubectl delete pod <pod-name> -n homelab

# Force delete a stuck terminating pod
kubectl delete pod <pod-name> -n homelab --grace-period=0 --force
```

### 4.4 Deployment Operations

```bash
# Create a Deployment imperatively (always use dry-run first)
kubectl create deployment <name> --image=<image> --dry-run=client -o yaml > deploy.yaml
# Edit deploy.yaml, then:
kubectl apply -f deploy.yaml

# Scale (remember: single-instance rule — only scale to 0 or 1)
kubectl scale deployment/<name> --replicas=0 -n homelab
kubectl scale deployment/<name> --replicas=1 -n homelab

# Restart all pods in a Deployment without downtime
kubectl rollout restart deployment/<name> -n homelab

# Watch rollout progress
kubectl rollout status deployment/<name> -n homelab

# Roll back to previous revision
kubectl rollout undo deployment/<name> -n homelab

# View rollout history
kubectl rollout history deployment/<name> -n homelab

# Annotate a revision for tracking
kubectl annotate deployment/<name> -n homelab \
  kubernetes.io/change-cause="switched to Q8_0 model"
```

### 4.5 ConfigMap & Secret Management

```bash
# Create ConfigMap from literals
kubectl create configmap llama-cfg \
  --from-literal=NGL=99 \
  --from-literal=CTX=32768 \
  --from-literal=BATCH=2048 \
  --from-literal=HSA_OVERRIDE_GFX_VERSION=10.3.0 \
  -n homelab \
  --dry-run=client -o yaml > cm.yaml

# Create ConfigMap from a file
kubectl create configmap llamacpp-entrypoint \
  --from-file=entrypoint.sh=./scripts/entrypoint.sh \
  -n homelab \
  --dry-run=client -o yaml > entrypoint-cm.yaml

# Edit a ConfigMap live
kubectl edit configmap llama-cfg -n homelab
# Changes take effect on next pod restart (not auto-applied to running pods)

# View a ConfigMap
kubectl get configmap llama-cfg -n homelab -o yaml

# Create a Secret
kubectl create secret generic hf-secret \
  --from-literal=HF_TOKEN='' \
  -n homelab \
  --dry-run=client -o yaml > secret.yaml

# View a Secret (base64-encoded values)
kubectl get secret hf-secret -n homelab -o yaml

# Decode a Secret value
kubectl get secret hf-secret -n homelab \
  -o jsonpath='{.data.HF_TOKEN}' | base64 --decode
```

### 4.6 PersistentVolume & PersistentVolumeClaim

```bash
# Check PV and PVC status — PVC must be Bound before pods can start
kubectl get pv,pvc -n homelab

# Detailed PVC diagnostics — check storageClassName and capacity match
kubectl describe pvc models-pvc -n homelab

# Check what is actually consuming the PVC from inside a pod
kubectl exec deployment/model-loader -n homelab -- df -h /models

# Common binding failures:
# - storageClassName mismatch between PV and PVC
# - /mnt/models does not exist on the host node
# - PV is in Released state from a previous PVC (Retain policy)
#   Fix: kubectl edit pv models-pv → remove .spec.claimRef
```

### 4.7 Service Operations

```bash
# List services and their ports
kubectl get svc -n homelab

# Detailed service — check selector matches pod labels
kubectl describe svc llama-server -n homelab

# Create a NodePort service imperatively
kubectl create service nodeport llama-server \
  --tcp=55262:55262 \
  --node-port=30262 \
  --dry-run=client -o yaml > svc.yaml

# Temporary port-forward for local access
kubectl port-forward --address 0.0.0.0 svc/llama-server 55262:55262 -n homelab

# Temporary port-forward to a specific pod
kubectl port-forward --address 0.0.0.0 pod/<pod-name> 55262:55262 -n homelab
```

### 4.8 Events & Diagnostics

```bash
# Cluster-wide events sorted by time — first stop for debugging
kubectl get events -n homelab --sort-by='.lastTimestamp'

# Warning events only
kubectl get events -n homelab \
  --field-selector type=Warning \
  --sort-by='.lastTimestamp'

# Top resource consumers — requires metrics-server
kubectl top nodes
kubectl top pods -n homelab

# Install metrics-server (kubeadm clusters do not include it by default)
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
# On single-node kubeadm without TLS certs for kubelet:
kubectl patch deployment metrics-server -n kube-system \
  --type='json' \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```

### 4.9 Labels & Selectors

```bash
# Add a label to a pod
kubectl label pod <pod-name> -n homelab tier=inference

# Remove a label
kubectl label pod <pod-name> -n homelab tier-

# Filter resources by label
kubectl get pods -n homelab -l app=llamacpp

# Show labels on all pods
kubectl get pods -n homelab --show-labels
```

### 4.10 Resource Patching

```bash
# Patch a resource inline (JSON merge patch)
kubectl patch deployment llamacpp -n homelab \
  --type merge \
  -p '{"spec":{"replicas":0}}'

# Strategic merge patch — replace a specific field
kubectl patch configmap llama-cfg -n homelab \
  --type merge \
  -p '{"data":{"CTX":"32768"}}'

# Replace a resource field using JSON patch
kubectl patch deployment llamacpp -n homelab \
  --type='json' \
  -p='[{"op":"replace","path":"/spec/replicas","value":0}]'
```

### 4.11 kubeadm Cluster Operations

```bash
# Check control plane component health
kubectl get componentstatuses   # deprecated in v1.20+ but still useful
kubectl get pods -n kube-system

# View kubeadm config that was used at init
kubectl get configmap kubeadm-config -n kube-system -o yaml

# Generate a new worker join token (not needed for single-node but useful to know)
kubeadm token create --print-join-command

# Upgrade kubeadm version (do not do mid-session; requires drain)
# Step 1: sudo apt-get install kubeadm=<new-version>
# Step 2: sudo kubeadm upgrade plan
# Step 3: sudo kubeadm upgrade apply <version>
# Step 4: sudo apt-get install kubelet=<new-version> kubectl=<new-version>
# Step 5: sudo systemctl daemon-reload && sudo systemctl restart kubelet

# Full cluster reset (destructive — destroys all workloads)
sudo kubeadm reset --force
sudo rm -rf /etc/cni/net.d
sudo ipvsadm --clear 2>/dev/null || true
sudo iptables -F && sudo iptables -X
# Then re-run kubeadm init (see Section 5)
```

### 4.12 RBAC

```bash
# View existing ClusterRoles and Roles
kubectl get clusterroles
kubectl get roles -n homelab

# Create a Role that allows reading pods
kubectl create role pod-reader \
  --verb=get,list,watch \
  --resource=pods \
  -n homelab \
  --dry-run=client -o yaml

# Create a RoleBinding
kubectl create rolebinding pod-reader-binding \
  --role=pod-reader \
  --serviceaccount=homelab:default \
  -n homelab \
  --dry-run=client -o yaml

# Check what a ServiceAccount can do
kubectl auth can-i list pods \
  --namespace=homelab \
  --as=system:serviceaccount:homelab:default
```

### 4.13 NetworkPolicy

NetworkPolicies are applied with `kubectl apply -f main.yaml`. The policy in `main.yaml` allows all traffic within the `homelab` namespace and ingress from `kourier-system` and `knative-serving`.

```bash
# List active NetworkPolicies
kubectl get networkpolicy -n homelab

# Describe a policy — shows pod selector and ingress/egress rules
kubectl describe networkpolicy allow-internal -n homelab

# Test connectivity from a debug pod
kubectl run debug --rm -it --image=busybox:1.36 \
  -n homelab --restart=Never -- /bin/sh
# Inside: wget -qO- http://llama-server:55262/health
```

### 4.14 Storage Class & Host Directory

```bash
# List StorageClasses
kubectl get storageclass

# The manual StorageClass used by this cluster has no provisioner.
# The PV must be created manually in main.yaml before the PVC can bind.
# Always verify the host directory exists before applying main.yaml:
ls -la /mnt/models
# If missing:
sudo mkdir -p /mnt/models/{hub,storage,active}
sudo chmod 777 /mnt/models
```

---

## 5. Prerequisites & One-Time Setup

### 5.1 containerd

```bash
sudo apt-get update && sudo apt-get install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
```

### 5.2 kubeadm, kubelet, kubectl

```bash
K8S_VERSION="1.30.0-1.1"
sudo apt-get install -y \
  kubelet=${K8S_VERSION} \
  kubeadm=${K8S_VERSION} \
  kubectl=${K8S_VERSION}
sudo apt-mark hold kubelet kubeadm kubectl
sudo swapoff -a
sudo sed -i '/swap/s/^/#/' /etc/fstab
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/k8s.conf
sudo sysctl --system
```

### 5.3 kubeadm init

```bash
NODE_IP="192.168.1.83"
POD_CIDR="10.244.0.0/16"
sudo kubeadm init \
  --apiserver-advertise-address=${NODE_IP} \
  --pod-network-cidr=${POD_CIDR} \
  --node-name=homelab-node
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
kubectl taint nodes homelab-node node-role.kubernetes.io/control-plane:NoSchedule-
kubectl get nodes
```

### 5.4 CNI — Flannel

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
kubectl get pods -n kube-flannel -w
# Wait until all flannel pods are Running
```

### 5.5 AMD ROCm device plugin

```bash
kubectl apply -f https://raw.githubusercontent.com/ROCm/k8s-device-plugin/master/k8s-ds-amdgpu-dp.yaml
kubectl describe node homelab-node | grep -A10 "Allocatable"
# Must show: amd.com/gpu: 1
```

### 5.6 Knative Serving + Kourier

```bash
KNATIVE_VERSION="v1.14.0"
kubectl apply -f https://github.com/knative/serving/releases/download/knative-${KNATIVE_VERSION}/serving-crds.yaml
kubectl apply -f https://github.com/knative/serving/releases/download/knative-${KNATIVE_VERSION}/serving-core.yaml
kubectl apply -f https://github.com/knative/net-kourier/releases/download/knative-${KNATIVE_VERSION}/kourier.yaml
kubectl patch configmap/config-network \
  -n knative-serving \
  --type merge \
  -p '{"data":{"ingress-class":"kourier.ingress.networking.knative.dev"}}'
NODE_IP="192.168.1.83"
kubectl patch configmap/config-domain \
  -n knative-serving \
  --type merge \
  -p "{\"data\":{\"${NODE_IP}.sslip.io\":\"\"}}"
kubectl get pods -n knative-serving
kubectl get pods -n kourier-system
```

### 5.7 Host storage directory

```bash
sudo mkdir -p /mnt/models/{hub,storage,active}
sudo chmod 777 /mnt/models
ls -la /mnt/models
```

### 5.8 Load the model-loader image into containerd

```bash
docker build -t model-loader:1.0.1 ./apps/loader
docker save model-loader:1.0.1 | sudo ctr -n k8s.io images import -
sudo crictl images | grep model-loader
# Must show: docker.io/library/model-loader   1.0.1
```

---

## 6. Manifest Authoring Rules

**Never paste raw YAML into a terminal.** Generate, edit, validate, then apply.

### Step 1 — Generate a skeleton imperatively

```bash
# Pod
kubectl run <name> --image=<image> --restart=Never \
  --dry-run=client -o yaml > pod.yaml

# Deployment
kubectl create deployment <name> --image=<image> \
  --dry-run=client -o yaml > deploy.yaml

# NodePort Service
kubectl create service nodeport <name> \
  --tcp=<port>:<port> \
  --node-port=<nodeport> \
  --dry-run=client -o yaml > svc.yaml

# ConfigMap from literals
kubectl create configmap <name> \
  --from-literal=<key>=<value> \
  --dry-run=client -o yaml > cm.yaml

# ConfigMap from a file
kubectl create configmap <name> \
  --from-file=<key>=<path-to-file> \
  --dry-run=client -o yaml > cm.yaml

# Secret
kubectl create secret generic <name> \
  --from-literal=<key>=<value> \
  --dry-run=client -o yaml > secret.yaml
```

### Step 2 — Edit the file

Open the generated YAML and add:
- `namespace: homelab` under `metadata`
- `replicas: 1` (never higher on this machine)
- `strategy.type: Recreate` on GPU Deployments (prevents two pods sharing the GPU during rollout)
- `resources.requests` and `resources.limits` on every container
- `imagePullPolicy: IfNotPresent` (images are loaded locally, not pulled from a registry)
- `tolerations` for `node.kubernetes.io/disk-pressure` (single-node disk pressure is common)
- `envFrom` or `env.valueFrom.configMapKeyRef` — never hardcode values inline
- `readinessProbe` and `livenessProbe` on long-running services

### Step 3 — Validate before applying

```bash
kubectl apply --dry-run=client -f <file>.yaml
# No output or "configured (dry run)" = valid
# Error output = fix before applying
```

### Step 4 — Apply and confirm

```bash
kubectl apply -f <file>.yaml
kubectl get pods -n homelab -w
```

### Key fields for GPU pods

Every pod that uses the RX 6800 must include these fields. If any are missing, add them:

```
env: HSA_OVERRIDE_GFX_VERSION = "10.3.0"
resources.limits: amd.com/gpu: "1"
volumeMounts: /dev/kfd and /dev/dri (hostPath)
```

Without `amd.com/gpu: "1"` in limits, the scheduler gives zero GPU exclusivity — two pods can corrupt VRAM simultaneously.

---

## 7. Full Deploy Sequence (Fresh Cluster)

```bash
# Step 0 — Clean slate (only when rebuilding)
kubectl delete ns homelab --ignore-not-found
kubectl get ns homelab   # repeat until "not found"

# Step 1 — Infrastructure
kubectl apply -f main.yaml
kubectl get pvc -n homelab
# models-pvc must show STATUS=Bound before continuing

# Step 2 — Model Loader
kubectl apply -f model-loader.yaml
kubectl get pods -n homelab -w
# Wait until: model-loader-<hash>   1/1   Running

# Step 3 — Port-forward the loader and trigger download
kubectl port-forward --address 0.0.0.0 svc/model-loader 5623:5623 -n homelab &
LOADER_PF_PID=$!
curl --retry 5 --retry-delay 2 http://localhost:5623/ping
curl -X POST http://localhost:5623/load \
  -H "Content-Type: application/json" \
  -d '{"repo":"unsloth/gemma-4-E4B-it-GGUF","file":"gemma-4-E4B-it-Q4_K_M.gguf"}'
kubectl logs deployment/model-loader -n homelab -f
# Wait for: INFO: Successfully activated model: gemma-4-E4B-it-Q4_K_M.gguf

# Step 4 — Deploy llama.cpp (serverless preferred)
kubectl apply -f llamacpp-serverless.yaml
# Fallback only if Knative is unavailable:
# kubectl apply -f llamacpp-deploy.yaml

# Step 5 — Expose on LAN
kill $LOADER_PF_PID 2>/dev/null
./start_api.sh

# Step 6 — Confirm
sleep 5
curl -s http://localhost:55262/health
curl -s http://localhost:55262/v1/models
# Success: {"object":"list","data":[{"id":"gemma-4-E4B-it-Q4_K_M.gguf",...}]}
```

---

## 8. Daily Startup Sequence

```bash
# 1. Verify node
kubectl get nodes
# Expected: homelab-node   Ready   control-plane

# 2. Check pods
kubectl get pods -n homelab
# llamacpp pod may be 0/1 if serverless and idle — that is normal

# 3. Restore port-forwards
./start_api.sh

# 4. Confirm inference
curl -s http://localhost:55262/health
curl -s http://localhost:55262/v1/models
```

Decision shortcuts:
- Pods Running from yesterday → skip to step 3
- CrashLoopBackOff → Section 17 Troubleshooting
- Fresh cluster → Section 7 Full Deploy Sequence
- About to game → Section 20 GPU Handover

---

## 9. Serverless Architecture

### Scale-to-Zero Contract

| Setting | Value | Effect |
|---------|-------|--------|
| `minScale` | `0` | pod terminates when idle timeout expires |
| `maxScale` | `1` | never run more than one GPU pod |
| `containerConcurrency` | `1` | queue requests, never parallel GPU inference |
| `timeoutSeconds` | `1200` | 20-minute idle window before scale-to-zero |
| `progress-deadline` | `600s` | allow 10 min for ROCm pull + model load on cold start |

### Cold-Start Latency

- Gemma-4-E4B Q4_K_M (~4.7 GB): 15–45 seconds from first request to first token
- The ROCm image must already be in containerd's local cache (first pull can take 2–5 min)
- The GGUF must be pre-downloaded to `/mnt/models/storage/` — the serverless pod does not trigger downloads
- The `wait-for-model` initContainer blocks pod start until the file exists

### Accessing the Knative Service

```bash
# Get the Kourier NodePort
kubectl get svc kourier -n kourier-system
# Example: kourier   ...   80:31080/TCP

NODE_IP="192.168.1.83"
KOURIER_NODEPORT="31080"   # replace with actual value

# Get the Knative service hostname
kubectl get ksvc llamacpp-serverless -n homelab
# URL column: http://llamacpp-serverless.homelab.192.168.1.83.sslip.io

KSVC_HOST="llamacpp-serverless.homelab.${NODE_IP}.sslip.io"

# Port-forward Kourier locally (easiest method)
kubectl port-forward --address 0.0.0.0 svc/kourier 55262:80 -n kourier-system &
curl -H "Host: ${KSVC_HOST}" http://localhost:55262/v1/models

# Via NodePort directly (no port-forward needed)
curl -H "Host: ${KSVC_HOST}" http://${NODE_IP}:${KOURIER_NODEPORT}/v1/models
```

---

## 10. GPU Workload Requirements

Any pod that uses the RX 6800 must have all of these. If any are missing, the GPU may be shared, causing VRAM corruption.

```bash
# 1. Confirm the GPU is allocatable
kubectl describe node homelab-node | grep -A10 "Allocatable"
# Must show: amd.com/gpu: 1

# 2. Confirm the device plugin DaemonSet is running
kubectl get daemonset -n kube-system | grep amd
# Must show 1 desired / 1 ready

# 3. Confirm a running pod has the GPU claimed
kubectl describe pod <llama-pod-name> -n homelab | grep -A5 "Limits"
# Must show: amd.com/gpu: 1

# 4. Confirm ROCm sees the hardware from inside the pod
kubectl exec -it <llama-pod-name> -n homelab -- rocminfo | grep -A3 "Agent "
kubectl logs <llama-pod-name> -n homelab | grep -i "ggml_roc"
# Must show: ggml_roc_init: found 1 ROCm device(s)
```

Required fields in every GPU pod manifest:
- `env`: `HSA_OVERRIDE_GFX_VERSION: "10.3.0"`
- `resources.limits`: `amd.com/gpu: "1"`
- `volumeMounts` + `volumes`: hostPath entries for `/dev/kfd` and `/dev/dri`

---

## 11. Model Loader API

The model-loader is the only permitted path for writing GGUF files into cluster storage.

```bash
# Ensure port-forward is active
kubectl port-forward --address 0.0.0.0 svc/model-loader 5623:5623 -n homelab &

# Health
curl http://localhost:5623/ping
# {"status":"ok"}

# List stored GGUFs
curl http://localhost:5623/models

# Check download progress
curl http://localhost:5623/status
# {"status":"idle"} or {"status":"downloading","file":"...","progress":42.1}

# Download and activate a model (non-blocking)
curl -X POST http://localhost:5623/load \
  -H "Content-Type: application/json" \
  -d '{"repo":"unsloth/gemma-4-E4B-it-GGUF","file":"gemma-4-E4B-it-Q4_K_M.gguf"}'

# Watch until activated
kubectl logs deployment/model-loader -n homelab -f
# Success: INFO: Successfully activated model: gemma-4-E4B-it-Q4_K_M.gguf
```

### File layout on PVC

```
/models/
├── .lock               # present ONLY during active download — do not delete
├── hub/                # HuggingFace download cache
├── storage/            # permanent GGUF files
└── active/
    └── model.gguf      # symlink → ../storage/<current-model>.gguf
```

### Model identity check

```bash
kubectl logs <llama-pod-name> -n homelab | grep "general.name"
# Good:  general.name = gemma-4-E4B-it
# Bad:   general.name = TinyLlama   (file is corrupted or mislabeled)
```

If the name does not match the filename, the GGUF is corrupted. Fix:

```bash
sudo rm /mnt/models/storage/<bad-filename>.gguf
curl -X POST http://localhost:5623/load \
  -H "Content-Type: application/json" \
  -d '{"repo":"<correct-repo>","file":"<correct-filename>.gguf"}'
```

---

## 12. Chat Template Rules

| Model family | Template argument | Rationale |
|-------------|------------------|-----------|
| Gemma (all) | omit `--chat-template` | llama-server reads `tokenizer.chat_template` from GGUF metadata automatically |
| LLaMA-3.x | `--chat-template llama3` | not embedded in all builds |
| Mistral | `--chat-template mistral` | not embedded in all builds |
| Phi-3 | `--chat-template phi3` | not embedded in all builds |

Never hardcode a Jinja template string for Gemma. Hardcoding causes broken turn formatting.

```bash
# Verify auto-detection worked
kubectl logs <llama-pod-name> -n homelab | grep -i "chat.template\|chat_template"
# Healthy: shows template name or structure
# Broken:  raw Jinja with <start_of_turn> appearing in responses
```

---

## 13. ConfigMap Reference (`llama-cfg`)

| Key | Default | Notes |
|-----|---------|-------|
| `DEFAULT_MODEL_REPO` | `unsloth/gemma-4-E4B-it-GGUF` | HF repo ID |
| `DEFAULT_MODEL_FILE` | `gemma-4-E4B-it-Q4_K_M.gguf` | exact GGUF filename |
| `NGL` | `99` | GPU layers; `0` = CPU-only |
| `CTX` | `32768` | context window — powers of 2 only |
| `BATCH` | `2048` | prompt batch size |
| `HSA_OVERRIDE_GFX_VERSION` | `10.3.0` | RX 6800 ROCm compat |
| `HF_HUB_DIR` | `/models/hub` | HF cache root |
| `HF_STORAGE_DIR` | `/models/storage` | GGUF permanent storage |
| `HF_ACTIVE_DIR` | `/models/active` | active model symlink dir |
| `HOST` | `0.0.0.0` | llama-server bind address |
| `PORT` | `55262` | llama-server HTTP port |

**Live value update:**

```bash
kubectl edit configmap llama-cfg -n homelab
# Change the value, save and exit
kubectl rollout restart deployment/llamacpp -n homelab
# For Knative ksvc, force a new revision:
kubectl annotate ksvc llamacpp-serverless \
  serving.knative.dev/rolloutDuration="0s" \
  -n homelab --overwrite
```

---

## 14. Networking

### Service exposure decision tree

```
Internal cluster traffic only?        → ClusterIP
LAN access, no Knative?               → NodePort (30000 + port digits)
Serverless scale-to-zero required?    → Knative ksvc + Kourier
One-off development access?           → kubectl port-forward --address 0.0.0.0
Persistent LAN access across reboots? → homelab-router.service (systemd)
```

### expose-homelab.sh and start_api.sh

These scripts are in the project root. They manage background port-forward processes.

```bash
# Restart all port-forwards manually
./start_api.sh

# Check the systemd service that auto-runs expose-homelab.sh on boot
sudo systemctl status homelab-router.service
sudo systemctl restart homelab-router.service

# View logs for the systemd service
journalctl -u homelab-router.service -f
```

---

## 15. Rolling Updates & Model Switches

```bash
# Step 1 — Update ConfigMap with new model filename
kubectl edit configmap llama-cfg -n homelab
# Change DEFAULT_MODEL_FILE to the new filename

# Step 2 — Trigger download
curl -X POST http://localhost:5623/load \
  -H "Content-Type: application/json" \
  -d '{"repo":"unsloth/gemma-4-E4B-it-GGUF","file":"gemma-4-E4B-it-Q8_0.gguf"}'

# Step 3 — Watch until activation
kubectl logs deployment/model-loader -n homelab -f
# Wait for: INFO: Successfully activated model: gemma-4-E4B-it-Q8_0.gguf

# Step 4 — Restart inference pod
kubectl rollout restart deployment/llamacpp -n homelab
kubectl rollout status deployment/llamacpp -n homelab

# Step 5 — Verify
curl -s http://localhost:55262/v1/models | python3 -m json.tool

# Rollback
kubectl rollout undo deployment/llamacpp -n homelab
# Note: rollback reverts the pod spec but not the symlink.
# To fully revert, re-POST the previous model and restart again.
```

---

## 16. Disk Management

```bash
# Check PVC usage
kubectl exec deployment/model-loader -n homelab -- df -h /models

# List stored GGUFs
kubectl exec deployment/model-loader -n homelab -- ls -lh /models/storage/

# Check active symlink
kubectl exec deployment/model-loader -n homelab -- ls -la /models/active/

# Check host disk
df -h /mnt/models
df -h /   # watch root for eviction threshold

# Clean incomplete downloads
sudo find /mnt/models/hub -name "*.incomplete" -delete
sudo find /mnt/models/hub -name "*.part" -delete

# Wipe HF cache (safe — GGUFs remain in /storage)
sudo rm -rf /mnt/models/hub/*

# Delete a specific stored model (confirm it is not active first)
kubectl exec deployment/model-loader -n homelab -- readlink /models/active/model.gguf
sudo rm /mnt/models/storage/<model-filename>.gguf

# Prune unused container images
sudo crictl rmi --prune
```

---

## 17. Troubleshooting Playbook

| Symptom | First command | Common fix |
|---------|--------------|------------|
| Pod `Pending` | `kubectl describe pod <name> -n homelab` | Disk pressure taint → add toleration; GPU missing → check device plugin |
| `CrashLoopBackOff` | `kubectl logs <name> -n homelab --previous` | Wrong model path, missing env var, entrypoint script error |
| `Init:0/1` stuck | `kubectl logs <pod> -c wait-for-model -n homelab` | Model not downloaded → check loader status |
| Weird AI responses | `kubectl logs <pod> -n homelab \| grep "general.name"` | Corrupted GGUF or wrong chat template (Section 12) |
| Port-forward dead | `pkill -f "kubectl port-forward"` then `./start_api.sh` | Session died |
| GPU not detected | `kubectl describe node homelab-node \| grep amd` | Device plugin DaemonSet crashed |
| `ImagePullBackOff` | `kubectl describe pod <name> -n homelab` | Re-run `docker save \| ctr import` |
| PVC `Pending` | `kubectl get pvc,pv -n homelab` | storageClass mismatch or `/mnt/models` missing |
| Knative never scales up | `kubectl get revisions -n homelab` then `kubectl describe revision <name>` | Pod crash on cold start |
| `/v1/models` returns empty | `kubectl logs <llama-pod> -n homelab \| tail -30` | Wrong symlink path |
| Disk pressure eviction | `df -h /` | Clean HF cache: `rm -rf /mnt/models/hub/*` |

### Quick debug pod

```bash
kubectl run debug --rm -it \
  --image=busybox:1.36 \
  -n homelab \
  --restart=Never \
  -- /bin/sh
# Inside:
# wget -qO- http://llama-server:55262/health
# wget -qO- http://model-loader:5623/ping
```

### GPU allocation diagnostics

```bash
kubectl describe pod <llama-pod-name> -n homelab | grep -A5 "Limits"
# Must show: amd.com/gpu: 1

kubectl exec -it <llama-pod-name> -n homelab -- rocminfo | head -40
kubectl logs <llama-pod-name> -n homelab | grep -i "roc\|gpu\|ggml"
# Must show: ggml_roc_init: found 1 ROCm device(s)

kubectl exec -it <llama-pod-name> -n homelab -- ls -la /dev/kfd /dev/dri/
# /dev/kfd must exist and be accessible
```

---

## 18. CKAD Practice Checklist

These primitives appear most frequently in CKAD exams. All are present in this cluster.

- [ ] Create a ConfigMap and mount as env vars (`llama-cfg` → llamacpp pod)
- [ ] Create a Secret and reference in a pod (`hf-secret` → `HF_TOKEN`)
- [ ] Write an `initContainer` that gates on a file existing (`wait-for-model`)
- [ ] Add `readinessProbe` and `livenessProbe` with `httpGet`
- [ ] Set `resources.requests` and `resources.limits` on every container
- [ ] Add `securityContext` (`runAsNonRoot: true`, `readOnlyRootFilesystem: true`)
- [ ] Use `kubectl rollout restart` / `rollout status` / `rollout undo`
- [ ] Write a `NetworkPolicy` with namespace selectors
- [ ] Create a `PersistentVolume` + `PersistentVolumeClaim` with `storageClassName: manual`
- [ ] Use `--dry-run=client -o yaml` to generate skeletons, edit, then apply
- [ ] Use `kubectl get events -n homelab --sort-by='.lastTimestamp'` to debug
- [ ] Write a Deployment with `strategy.type: Recreate` (GPU — no rolling update)
- [ ] Add `tolerations` for node conditions (disk-pressure)
- [ ] Configure Knative `containerConcurrency` and `autoscaling` annotations

```bash
# Run test.sh before any exam submission or cluster apply
./test.sh
```

---

## 19. Rolling Out New Services

1. Pick a name → map letters to dial-pad digits for the port
2. Generate manifests imperatively (`kubectl create ... --dry-run=client -o yaml`)
3. Edit the generated file: add namespace, single replica, resource limits, imagePullPolicy
4. Validate: `kubectl apply --dry-run=client -f <file>.yaml`
5. Apply: `kubectl apply -f <file>.yaml`
6. Add a port-forward line to `expose-homelab.sh` (comment style — never delete old entries)
7. Add the port to the table in Section 3

```bash
# Example: adding a service called CHAT (C-H-A-T = 2428)
kubectl create deployment chat \
  --image=<image-name>:<tag> \
  --dry-run=client -o yaml > chat-deploy.yaml

kubectl create service nodeport chat \
  --tcp=2428:2428 \
  --node-port=32428 \
  --dry-run=client -o yaml > chat-svc.yaml

# Edit both files, then:
kubectl apply --dry-run=client -f chat-deploy.yaml -f chat-svc.yaml
kubectl apply -f chat-deploy.yaml -f chat-svc.yaml -n homelab
```

---

## 20. Gaming / VFIO GPU Handover

The inference pod must be fully terminated before VFIO unbinds the PCIe device. Running a Kubernetes GPU pod at the same time as VFIO passthrough will corrupt VRAM and likely require a hard reboot.

### Pre-game: force GPU release

```bash
NAMESPACE="homelab"
KSVC_NAME="llamacpp-serverless"

# Scale down vanilla Deployment if running
kubectl scale deployment/llamacpp --replicas=0 -n ${NAMESPACE} 2>/dev/null || true

# Force Knative ksvc to scale to zero immediately (bypass idle timeout)
kubectl annotate ksvc ${KSVC_NAME} \
  autoscaling.knative.dev/minScale="0" \
  autoscaling.knative.dev/maxScale="0" \
  -n ${NAMESPACE} --overwrite

# Wait until no llamacpp pods are Running
kubectl get pods -n ${NAMESPACE} -l app=llamacpp -w
# Confirm: zero Running pods before starting the gaming VM
```

### Post-game: restore inference

```bash
NAMESPACE="homelab"
KSVC_NAME="llamacpp-serverless"

# Re-enable autoscaling (pod wakes on first request)
kubectl annotate ksvc ${KSVC_NAME} \
  autoscaling.knative.dev/maxScale="1" \
  -n ${NAMESPACE} --overwrite
# minScale stays at 0 — pod cold-starts on next request (~15–45s)

# Optional: trigger a warm-up request immediately
KSVC_HOST="llamacpp-serverless.homelab.192.168.1.83.sslip.io"
curl -s -H "Host: ${KSVC_HOST}" http://localhost:55262/health
```

---

## 21. Key Files Reference

| File | Purpose |
|------|---------|
| `main.yaml` | Namespace · PV · PVC · ConfigMap (`llama-cfg`) · Secret (`hf-secret`) · NetworkPolicy |
| `llamacpp-serverless.yaml` | Knative ksvc — scale-to-zero GPU inference **(preferred)** |
| `llamacpp-deploy.yaml` | Vanilla Deployment + NodePort — persistent networking fallback |
| `model-loader.yaml` | FastAPI model downloader · symlink manager |
| `expose-homelab.sh` | Port-forward bridge for persistent LAN access |
| `start_api.sh` | nohup wrapper — manually restart background port-forwards |
| `homelab-router.service` | systemd unit — auto-starts `expose-homelab.sh` on boot |
| `test.sh` | Validates all manifests with `--dry-run=client` |
| `game-start.sh` | Pre-game: force GPU scale-to-zero before VFIO handover |
| `game-stop.sh` | Post-game: restore Knative autoscaling after gaming session |
| `docs/GPU.md` | CPU → ROCm migration strategy |
| `docs/ENVIRONMENT.md` | Knative environment setup from zero |
| `docs/CKAD.md` | CKAD study guide using this cluster |
| `apps/loader/app.py` | Model loader FastAPI source |

---

> **Scope boundary:** This skill ends at a confirmed `/v1/models` JSON response. VFIO device binding, Proxmox, gaming VM scheduling, and Grafana are handled by separate skills.

---

If you want, I can generate any of the companion documents referenced here — `docs/ENVIRONMENT.md` for the full Knative-from-zero walkthrough, `docs/CKAD.md` with lab exercises mapped to these manifests, or `apps/loader/app.py` with the FastAPI source that matches the API contract in Section 11. I can also write `game-start.sh` and `game-stop.sh` as complete standalone scripts ready to drop into the project root.