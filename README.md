# amd-aim-demo

Deploy AMD Inference Microservices (AIMs) on Kubernetes with Argo CD and the AIM Engine operator.

| Component | Version |
|---|---|
| Argo CD | v3.6.3 |
| cert-manager | v1.21.3 |
| KServe | v0.20.0 |
| Node Feature Discovery | 0.20.1 |
| Gateway API CRDs | v1.7.0 |
| AIM Engine | 0.2.7 |

## Prerequisites

- Kubernetes 1.32+
- `kubectl`
- GPU nodes advertising `amd.com/gpu` (install the [AMD GPU Operator](https://github.com/ROCm/gpu-operator)). For kind, see [KIND Steps](#kind-steps).

## Deploy

Clone:

```bash
git clone https://github.com/christianh814/amd-aim-demo && cd amd-aim-demo
```

Install Argo CD:

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.3/manifests/install.yaml
kubectl -n argocd rollout status deploy/argocd-server --timeout=300s
```

Install the platform, in order:

```bash
kubectl apply -f platform/00-repositories.yaml
for app in 01-cert-manager 02-kserve-crd 03-kserve 04-nfd 04a-gateway-api-crds 05-aim-engine-crds 06-aim-engine; do
  res=$(kubectl apply -f platform/$app.yaml -o name)
  kubectl -n argocd wait "$res" --for=jsonpath='{.status.health.status}'=Healthy --timeout=10m
done
```

Deploy the models (synced from `models/` in this repo; change `repoURL` in `platform/07-models.yaml` if you fork):

```bash
kubectl apply -f platform/07-models.yaml
```

Check:

```bash
kubectl -n argocd get applications
kubectl -n aim-system get pods
kubectl get aimclustermodel
kubectl -n ai-demo get aimservice
```

## KIND Steps

Requires an AMD GPU on the host (`/dev/kfd` and `/dev/dri`). Run these before [Deploy](#deploy).

Create the cluster (passes the GPU into the node):

```bash
kind create cluster --config kind/kind-gpu.yaml
```

Install the AMD device plugin and node labeller (replaces the GPU Operator on kind):

```bash
kubectl apply -f https://raw.githubusercontent.com/ROCm/k8s-device-plugin/v1.31.0.12/k8s-ds-amdgpu-dp.yaml
kubectl apply -f https://raw.githubusercontent.com/ROCm/k8s-device-plugin/v1.31.0.12/k8s-ds-amdgpu-labeller.yaml
kubectl -n kube-system rollout status ds/amdgpu-device-plugin-daemonset --timeout=180s
```

Load the AIM image into the kind node (the model discovery Job runs it; avoids an ~11 GB pull inside kind):

```bash
docker pull amdenterpriseai/aim-qwen-qwen3-32b:0.13.0
kind load docker-image amdenterpriseai/aim-qwen-qwen3-32b:0.13.0 --name amd-gpu
```

Optional: test GPU scheduling.

```bash
kubectl apply -f kind/gpu-pods.yaml
kubectl logs gpu-pod
kubectl delete -f kind/gpu-pods.yaml
```

On non-Instinct GPUs, `AIMService` ends in `Failed` / `ProfileNotFound`. That is expected: the AIM has no profile for that hardware.

## Notes (AIM Engine 0.2.7)

- The CRDs ship in a separate chart (`05-aim-engine-crds`) and must sync before the operator.
- The operator crash-loops without the Gateway API CRDs, even with routing disabled (`04a-gateway-api-crds`).
- `AIMService` with `spec.model.name` needs the `aim.eai.amd.com/reconciler-pipeline: profile` annotation.
