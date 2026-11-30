<h1 align="center">homelab</h1>

<p align="center">
  <img src="static/homelab.jpg" alt="homelab" width="820">
</p>

<p align="center">
  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-1.35-326CE5?logo=kubernetes&logoColor=white">
  <img alt="Cilium" src="https://img.shields.io/badge/CNI-Cilium-F8C517?logo=cilium&logoColor=black">
  <img alt="Tailscale" src="https://img.shields.io/badge/Network-Tailscale-242424?logo=tailscale&logoColor=white">
  <img alt="NVIDIA" src="https://img.shields.io/badge/GPU-NVIDIA%20Operator-76B900?logo=nvidia&logoColor=white">
  <img alt="vLLM" src="https://img.shields.io/badge/Inference-vLLM%200.30-30A2FF">
  <img alt="Kustomize" src="https://img.shields.io/badge/Config-Kustomize-326CE5">
</p>

<p align="center">
  Infrastructure-as-code for a self-hosted Kubernetes lab: GPU inference, networking and platform tooling.<br>
  Everything I run, test and break at home lives here.
</p>

---

## Overview

This repository is the single source of truth for my homelab. It is a small hybrid-architecture cluster (an arm64 control plane, an amd64 GPU worker and a small amd64 worker) that I use to run day-to-day services and to try out cloud-native and AI-infrastructure tools before I'd trust them anywhere else.

All workloads are declarative and versioned: plain manifests composed with Kustomize, with images and upstream dependencies pinned to exact versions, and each design decision documented next to the code it explains.

## Architecture

```mermaid
flowchart LR
    user([Clients<br/>laptop · OpenWebUI · OpenCode])
    subgraph lan["Home LAN · static IPs"]
        subgraph cluster["Kubernetes · Cilium CNI"]
            cp["k8s-master<br/>Raspberry Pi · arm64<br/>control plane"]
            e1["endurance-1<br/>amd64<br/>worker"]
            subgraph w["heavy1 · amd64 · GPU worker"]
                gpu0["RTX 5060 Ti 16 GB"]
                gpu1["RTX 5060 Ti 16 GB"]
            end
        end
    end
    user -->|"OpenAI API / kubectl<br/>(LAN, or Tailscale away from home)"| lan
    cp -. schedules .-> w
    cp -. schedules .-> e1
```

| Node | Role | Hardware |
|---|---|---|
| `k8s-master` | Control plane | Raspberry Pi (arm64) |
| `heavy1` | Worker, GPU node (`nvidia.com/gpu` taint) | AMD Ryzen 5 5600G · 64 GB RAM · 2× NVIDIA RTX 5060 Ti 16 GB |
| `endurance-1` | Worker, no GPU (runs Argo CD) | Intel · 4 threads · 8 GB RAM |

## Projects

| Area | Description | Stack | Status |
|---|---|---|---|
| [GPU platform](k8s/nvidia-operator/) | GPU scheduling on Kubernetes using the host driver, with a `RuntimeClass` and device plugin | NVIDIA GPU Operator, Helm | ✅ Running |
| [LLM serving](k8s/vllm/qwen38-27b-single/) | A 27B coding model split across two consumer GPUs with tensor parallelism | vLLM, NVFP4, MTP speculative decoding | 💤 Standby |
| [LLM serving (llama.cpp)](k8s/llama.cpp/gemma4-26b-a4b/) | The voice's brain: Gemma 4 26B A4B (mixture of experts, ~3x faster than the dense 27B), with the [Qwen 27B](k8s/llama.cpp/qwen38-27b/) on standby. llama.cpp leaves ~6-7 GiB/GPU so the voice's TTS can run on a GPU | llama.cpp, GGUF Q4_K_XL, tensor-split | ✅ Running |
| [Voice assistant](k8s/esp32-homeai/) | Backend for an ESP32 smart speaker: speech-to-text, the in-cluster LLM, and a cloned movie-character voice (on a GPU share next to llama.cpp, or on the CPU) | faster-whisper, Qwen3-TTS 0.6B, FastAPI | ✅ Running |
| [Web search](k8s/searxng/) | Private metasearch (no cookies, no account) for the voice assistant's `web_search` tool | SearXNG | ✅ Running |
| [Cache-aware inference routing](k8s/vllm/qwen-llmd/) | Multi-replica serving with prefix-cache-aware load balancing, set up for A/B testing against round-robin | llm-d, Envoy `ext_proc`, Gateway API Inference Extension | 🧪 Experiment |
| [DNS & ad blocking](k8s/pihole/) | Network-wide DNS filtering for the house, on endurance-1's host network | Pi-hole | ✅ Running |
| [GitOps](k8s/argocd/) | Continuous reconciliation of this repository into the cluster, with auto-sync | Argo CD | ✅ Running |
| [Observability](k8s/grafana-dashboards/) | Metrics and dashboards for the cluster. Prometheus and Grafana come from the `kube-prometheus-stack` Helm chart in the `monitoring` namespace, not from this repo; the GPU, machine and markets dashboards live here | Prometheus, Grafana, Helm | ✅ Running |
| [Company AI platform](k8s/kserve/) | A self-hosted "OpenAI" like a big company's: one endpoint, several models, API keys and token quotas per team, usage dashboard. KServe is installed (Standard mode) and serves Qwen3.8-27B on vLLM; the rest is designed | KServe `LLMInferenceService`, llm-d, Envoy AI Gateway, vLLM | 🧪 Experiment |
| [Markets](k8s/markets/) | Prices and performance of world indexes, crypto, gold and EUR/USD for a Grafana dashboard | Python exporter, Yahoo Finance | ✅ Running |
| [etcd backups](k8s/etcd-backup/) | Nightly snapshot of the cluster's etcd (on k8s-master), checked and kept 14 days on endurance-1's disk | CronJob, etcdctl | 🛠️ Needs its Secret |

### Highlights

- **GPU scheduling**: node taints and tolerations, `runtimeClassName`, exclusive GPU allocation, and a `Recreate` strategy so two pods never compete for the same cards.
- **Capacity planning**: VRAM budgets worked out per replica (weights, CUDA graphs, FP8 KV cache) and documented in the manifests.
- **Inference routing**: an llm-d Endpoint Picker that keeps each conversation on the replica holding its KV cache, plus a calibration Job that measures this hardware so the routing parameters do not rely on upstream defaults measured on H100s.
- **Safe operations**: CRDs and namespaces kept out of disposable kustomizations, so `kubectl delete -k` can't take down shared resources. Config changes trigger rollouts through hashed ConfigMaps.

## Repository layout

```
.
├── raspizero/                Pi Zero 2 W: camera for Rocky's eyes (rocky-cam), fallback WiFi AP
└── k8s/
    ├── argocd/applications/      Argo CD Applications for the projects below
    ├── nvidia-operator/          GPU Operator installation
    │   └── time-slicing/         4 shares per GPU, so small GPU pods fit next to vLLM
    ├── grafana-dashboards/       Grafana dashboards for the GPUs, machines and markets
    ├── markets/                  exporter of market prices (Yahoo Finance) for the Markets dashboard
    ├── kserve/                   KServe install + design of the company-style OpenAI platform
    ├── pihole/                   Pi-hole: ad blocking DNS for the house, on endurance-1
    ├── etcd-backup/              nightly etcd snapshot of k8s-master, stored on endurance-1
    ├── esp32-homeai/             ESP32 voice assistant API (Whisper + LLM + Qwen3-TTS voice)
    │   ├── deploy/               the API on the CPU (Whisper + vLLM 27B + Qwen3-TTS)
    │   └── with-gpu/             overlay: TTS on a GPU share, LLM pointed at llama.cpp
    ├── llama.cpp/
    │   ├── gemma4-26b-a4b/       Gemma 4 26B A4B (MoE) GGUF: the voice's brain since 2026-10-28, ~3x faster than the 27B
    │   ├── qwen38-27b/           27B GGUF on llama.cpp (tensor-split): the first brain that left room for a GPU voice; standby
    │   └── shared/               the Service both llama.cpp brains share (pinned ClusterIP)
    ├── searxng/                  private metasearch engine for the voice assistant's web search
    └── vllm/
        ├── qwen38-27b-single/    single 27B model, TP=2 across both GPUs
        │   └── with-voice/       overlay: 16k context, leaves ~3.2 GiB/card for the voice assistant
        └── qwen-llmd/
            ├── model/            2× Qwen3-8B replicas, one per GPU
            └── llmd/             llm-d router, CRDs, calibration job, docs
```

Each project is self-contained, with its own `kustomization.yaml` (or install script) and, where useful, a README covering its design and runbook.

## Usage

```bash
# Render and review before applying
kubectl kustomize k8s/vllm/qwen38-27b-single/deploy

# Apply: commit and push, and Argo CD syncs it (k8s/argocd). Without an app:
kubectl apply -k k8s/vllm/qwen38-27b-single/deploy
```

## Roadmap

- [x] Kubernetes cluster on the home LAN with Cilium (Tailscale only for remote access)
- [x] NVIDIA GPU Operator
- [x] vLLM serving on consumer Blackwell GPUs
- [x] llm-d cache-aware router (standalone mode)
- [ ] Load test: llm-d vs round-robin (TTFT p50/p95, prefix-cache hit rate)
- [x] Prometheus + Grafana (Helm chart, not in this repo)
- [x] Argo CD (GitOps for this repository)
- [x] Pi-hole
- [x] Markets dashboard (indexes, crypto, gold, FX)
- [x] KServe (Standard mode)
- [ ] etcd backups (CronJob in Git, waiting for its client-certificate Secret)
- [ ] Company-style OpenAI platform: llm-d + Envoy AI Gateway, keys and token quotas per team
