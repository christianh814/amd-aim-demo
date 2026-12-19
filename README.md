# amd-aim-demo

Serve gpt-oss-120b on an AMD Instinct MI300X or MI325X with Kubernetes, Argo CD, and AMD Inference Microservices (AIMs). It runs on a single node (a GPU droplet with k3s) or on DigitalOcean Kubernetes (DOKS).

> **Status:** tested end to end in December 2026 on an AMD Developer Cloud droplet (k3s v1.36.7+k3s1, one MI325X) and on DOKS (v1.36.6, one MI325X). Also tested on one MI300X with AIM Engine 0.2.7.

| Component | Version |
|---|---|
| Argo CD | v3.6.3 |
| cert-manager | v1.21.3 |
| KServe | v0.20.0 |
| Gateway API CRDs | v1.7.0 |
| Node Feature Discovery | 0.20.1 |
| AMD GPU Operator | v1.5.1 |
| AIM Engine | 0.2.8 |
| gpt-oss-120b AIM | 2026.26.0 |
| local-path-provisioner (RWX storage) | v0.0.39 |

## Prerequisites

- A Kubernetes cluster, v1.32 to v1.36, with one AMD Instinct MI300X or MI325X node
- An amdgpu driver on that node that supports ROCm 10.0, which the model image uses (the [AMD Developer Cloud](https://www.amd.com/en/developer/resources/cloud-access/amd-developer-cloud.html) "ROCm 10.0" image, `amddeveloperclou-rocm100`, includes it)
- `kubectl` with cluster-admin access, and `git`
- `ReadWriteMany` storage for AIM Engine's model cache. On a single node, `platform/06-local-path-rwx.yaml` provides it. On DOKS, the overlay uses DigitalOcean's NFS instead. On any other cluster with more than one node, use real RWX storage (Longhorn, CephFS, NFS), and set its StorageClass in `platform/07-aim-engine.yaml`.

## Deploy

Clone and bootstrap. The first attempt fails while the Argo CD CRDs register, so the loop retries:

```bash
git clone https://github.com/christianh814/amd-aim-demo && cd amd-aim-demo
until kubectl apply --server-side -k bootstrap/; do sleep 5; done
```

On DOKS, use its overlay instead:

```bash
until kubectl apply --server-side -k bootstrap/overlays/doks/; do sleep 5; done
```

The DOKS overlay tolerates the GPU node's taint, stores the model on NFS, uses DOKS's own device plugin and Gateway API CRDs, and keeps the Services off the internet. `hack/droplet up --type doks` creates a cluster that works with it.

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

The model listens on NodePort `30800` (`models/gpt-oss-chat-nodeport.yaml`). The node has a public IP, so don't open that port to the internet. If you used `hack/droplet`, its firewall allows only your IP, so you can call `http://<node-ip>:30800` directly. On DOKS, the Service is `ClusterIP`, because DOKS opens NodePorts to the whole internet. Forward it with `kubectl -n ai-demo port-forward svc/gpt-oss-chat 8000:8000`. Otherwise, tunnel to it over SSH from your laptop:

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
| `bootstrap/` | Argo CD and the `platform` app-of-apps. `overlays/droplet` is the default, and `overlays/doks` has what's different on DOKS |
| `platform/` | Argo CD Applications, ordered by sync wave |
| `system/` | Kustomizations the Applications point to (Helm charts, their values, patches, and extra manifests) |
| `models/` | The AIM model, the AIM service, and a NodePort to reach it |
| `hack/droplet` | Creates a GPU droplet with k3s, or a DOKS cluster with `--type doks`. **`destroy` deletes every billable resource in the account** except that DOKS cluster. `--type doks` deletes the cluster and its NFS shares, and `--type all` deletes everything |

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

I ran into a few issues getting this working, and the files that work around them have comments saying why. The full write-up is in the blog post: [AMD Inference Microservices on Kubernetes with Argo CD](https://chernand.io/blog/amd-inference-microservices-on-kubernetes-with-argo-cd/).
