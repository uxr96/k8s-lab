# Lesson 3: Create a local cluster

_Dates: 2026-11-23 to 2026-11-28_

## Goal

Run a real Kubernetes cluster on the PC and talk to it with `kubectl`.

## Concepts

- **Cluster, node, control plane.** A cluster is a set of machines (*nodes*) that
  run containers. The *control plane* is the brain: the API server, the scheduler
  and etcd (the database holding the cluster's state). Here, a single node does
  both jobs: `kind-control-plane`.
- **kind = Kubernetes IN Docker.** Each "node" is actually a Docker container
  running Kubernetes inside it. `docker ps` shows `kind-control-plane` as a
  container.
- **kubectl talks to the API server**, never to containers directly. Which cluster
  it talks to is set by the **context** in the kubeconfig file (here `kind-kind`).
- **Namespaces** split a cluster into separate areas. System components live in
  `kube-system`; my stuff goes in `default` unless I say otherwise.

## Commands I worked out

| Command | What it does |
|---|---|
| `kind create cluster` | Creates a one-node cluster (image `kindest/node:v1.37.0`) and sets kubectl's context to `kind-kind`. |
| `kubectl config current-context` | Shows which cluster kubectl is pointed at. |
| `kubectl get namespaces` | Lists namespaces. This is how I found the `get` pattern. |
| `kubectl get nodes` | Lists nodes. `kind-control-plane` is `Ready`. |

## Gotchas

- **minikube failed on this ARM64 PC.** No windows-arm64 build of minikube exists.
  The x64 binary ran under emulation, picked amd64 images for the node, and
  `crictl` crashed inside it (exit 90, `RUNTIME_ENABLE`, Go `fatal error`).
  Fix: switched to kind. Full write-up:
  [postmortem](../postmortems/2026-11-28-minikube-arm64.md).
- **Debugging lesson:** rerunning with verbose logs (`--logtostderr=true`) is what
  showed the real cause (`kernelArch=x86_64` while Docker said `aarch64`).
- Cleanup: `minikube delete --purge` removed `~/.minikube`.
