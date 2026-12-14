# amd-aim-demo

Serve an LLM on an AMD Instinct MI300X with Kubernetes, Argo CD, and AMD Inference Microservices (AIMs).

> **Status:** the full bootstrap is tested on kind. The MI300X steps are not tested yet.

| Component | Version |
|---|---|
| Argo CD | v3.6.3 |
| cert-manager | v1.21.3 |
| KServe | v0.20.0 |
| Gateway API CRDs | v1.7.0 |
| Node Feature Discovery | 0.20.1 |
| AMD GPU Operator | v1.5.1 |
| AIM Engine | 0.2.7 |

## Prerequisites

- A Kubernetes cluster, v1.32 to v1.36, with an AMD Instinct MI300X node
- The amdgpu driver installed on that node (the [AMD Developer Cloud](https://www.amd.com/en/developer/resources/cloud-access/amd-developer-cloud.html) AI/ML-ready image includes it)
- `kubectl` with cluster-admin access, and `git`

## Deploy

Clone and bootstrap. The first attempt fails while the Argo CD CRDs register, so the loop retries:

```bash
git clone https://github.com/christianh814/amd-aim-demo && cd amd-aim-demo
until kubectl apply --server-side -k bootstrap/; do sleep 5; done
```

Wait for every Application to be `Synced` and `Healthy`:

```bash
kubectl -n argocd get applications -w
```

If you fork this repo, change every `repoURL` that points to it in `bootstrap/` and `platform/`.

## Verify

`Healthy` does not prove the GPU works. Check that the node advertises it:

```bash
kubectl get nodes -o custom-columns='NAME:.metadata.name,GPUS:.status.allocatable.amd\.com/gpu'
```

Check that AIM Engine recognized it and started the model:

```bash
kubectl get nodes --show-labels | tr ',' '\n' | grep aim-accelerator
kubectl -n ai-demo get aimservice,pods
```

The first start is slow. The GPU detector image and the model image are about 11 GB each, and the model weights download after that.

## Send a request

Find the model's Service, then forward a port to it:

```bash
kubectl -n ai-demo get svc
kubectl -n ai-demo port-forward svc/<service-name> 8000:80
```

From a second shell:

```bash
curl -s http://localhost:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model": "Qwen/Qwen3-32B", "messages": [{"role": "user", "content": "What is ROCm?"}]}'
```

## Layout

| Path | Contents |
|---|---|
| `bootstrap/` | Argo CD and the `platform` app-of-apps |
| `platform/` | Argo CD Applications, ordered by sync wave |
| `system/` | Components that need more than Helm values |
| `models/` | The AIM model and service |

## If you're running locally on kind

You can test the install on a Linux host with an AMD GPU, but the model only runs on supported Instinct GPUs. On other GPUs, `AIMService` ends in `Failed` / `ProfileNotFound`.

Create the cluster and load the model image, so kind doesn't download about 11 GB each time you recreate it:

```bash
kind create cluster --config kind/kind-gpu.yaml
docker pull amdenterpriseai/aim-qwen-qwen3-32b:0.13.0
kind load docker-image amdenterpriseai/aim-qwen-qwen3-32b:0.13.0 --name amd-gpu
```

Bootstrap:

```bash
until kubectl apply --server-side -k bootstrap/; do sleep 5; done
```

After the Applications are healthy, label the node so the GPU Operator and AIM Engine use it:

```bash
kubectl label node amd-gpu-control-plane feature.node.kubernetes.io/amd-gpu=true
```

## Notes

- The Developer Cloud exposes the MI300X as a virtual GPU, which the GPU Operator labels `amd-vgpu`. The operator's default config and AIM Engine both look for `amd-gpu`, so `system/amd-gpu-operator/vgpu-node-label.yaml` adds it.
- AIM Engine 0.2.7 ships its CRDs in a separate chart, which must sync first.
- AIM Engine 0.2.7 crash-loops without the Gateway API CRDs, even with routing disabled.
- In AIM Engine 0.2.7, an `AIMService` that uses `spec.model.name` needs the `aim.eai.amd.com/reconciler-pipeline: profile` annotation.
- On k3s, install with `--disable traefik`. The bundled Traefik installs its own Gateway API CRDs, which conflict with `platform/04a-gateway-api-crds.yaml`.
