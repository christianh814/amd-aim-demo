# amd-aim-demo

Serve gpt-oss-120b on an AMD Instinct MI300X or MI325X with Kubernetes, Argo CD, and AMD Inference Microservices (AIMs).

> **Status:** tested end to end on one MI325X (AMD Developer Cloud, k3s v1.36.7+k3s1) on 2026-12-16. Not yet run on an MI300X.

| Component | Version |
|---|---|
| Argo CD | v3.6.3 |
| cert-manager | v1.21.3 |
| KServe | v0.20.0 |
| Gateway API CRDs | v1.7.0 |
| Node Feature Discovery | 0.20.1 |
| AMD GPU Operator | v1.5.1 |
| AIM Engine | 0.2.7 |
| gpt-oss-120b AIM | 2026.26.0 |
| local-path-provisioner (RWX storage) | v0.0.39 |

## Prerequisites

- A Kubernetes cluster, v1.32 to v1.36, with one AMD Instinct MI300X or MI325X node
- An amdgpu driver on that node that supports ROCm 10.0, which the model image uses (the [AMD Developer Cloud](https://www.amd.com/en/developer/resources/cloud-access/amd-developer-cloud.html) "ROCm 10.0" image, `amddeveloperclou-rocm100`, includes it)
- `kubectl` with cluster-admin access, and `git`
- `ReadWriteMany` storage for AIM Engine's model cache. On a single node, `platform/05b-local-path-rwx.yaml` provides it. On more than one node, use real RWX storage (Longhorn, CephFS, NFS), and set its StorageClass in `platform/06-aim-engine.yaml`.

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

The first start is slow. The GPU detector image is about 11 GB and the model image about 9 GB. The model weights, about 61 GiB, download into a PVC after that.

## Send a request

The model listens on NodePort `30800` (`models/gpt-oss-chat-nodeport.yaml`). The node has a public IP, so don't open that port to the internet. Tunnel to it over SSH from your laptop instead:

```bash
ssh -N -L 8000:localhost:30800 root@<node-ip>
```

From a second shell on your laptop:

```bash
curl -s http://localhost:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model": "openai/gpt-oss-120b", "messages": [{"role": "user", "content": "What is ROCm? Answer in two sentences."}]}'
```

gpt-oss is a reasoning model, so the reply has a `reasoning` field next to `content`. Ask for a short answer, or it writes an essay.

## Layout

| Path | Contents |
|---|---|
| `bootstrap/` | Argo CD and the `platform` app-of-apps |
| `platform/` | Argo CD Applications, ordered by sync wave |
| `system/` | Components that need more than Helm values |
| `models/` | The AIM model, the AIM service, and a NodePort to reach it |

## If you're running locally on kind

You can test the install on a Linux host with an AMD GPU, but the model only runs on supported Instinct GPUs. On other GPUs, `AIMService` ends in `Failed` / `ProfileNotFound`.

Create the cluster and load the model image, so kind doesn't download about 9 GB each time you recreate it:

```bash
kind create cluster --config kind/kind-gpu.yaml
docker pull amdenterpriseai/aim-openai-gpt-oss-120b:2026.26.0
kind load docker-image amdenterpriseai/aim-openai-gpt-oss-120b:2026.26.0 --name amd-gpu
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

- The Developer Cloud exposes the GPU as a virtual function (VF), which the GPU Operator labels `amd-vgpu`. The operator's default config and AIM Engine both look for `amd-gpu`, so `system/amd-gpu-operator/vgpu-node-label.yaml` adds it.
- The AIM image tag matters. `2026.26.0` has optimized single-GPU profiles for both the MI300X and MI325X, so AIM Engine picks one by itself. Older tags have only unoptimized, manual-only profiles for the MI325X. Check with `docker run --rm <image> list-profiles`.
- AIM Engine always creates its model cache PVC as `ReadWriteMany`. k3s's built-in `local-path` StorageClass only supports `ReadWriteOnce`, so the PVC stays `Pending` while every Application reports `Healthy`. `platform/05b-local-path-rwx.yaml` adds a second local-path-provisioner in `sharedFileSystemPath` mode, with StorageClass `aim-rwx`. That mode is only safe on a single node.
- AIM Engine 0.2.7 ships its CRDs in a separate chart, which must sync first.
- AIM Engine 0.2.7 crash-loops without the Gateway API CRDs, even with routing disabled.
- In AIM Engine 0.2.7, an `AIMService` that uses `spec.model.name` needs the `aim.eai.amd.com/reconciler-pipeline: profile` annotation.
- AIM Engine names the KServe InferenceService `<aimservice>-<hash>`, and KServe only creates a ClusterIP Service. `models/gpt-oss-chat-nodeport.yaml` adds a fixed name and port by selecting the predictor pods on the `aim.eai.amd.com/service` label.
- On k3s, install with `--disable traefik`. The bundled Traefik installs its own Gateway API CRDs, which conflict with `platform/04a-gateway-api-crds.yaml`.
