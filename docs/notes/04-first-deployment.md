# Lesson 4: First Deployment

_Dates: 2026-11-28 to 2026-12-02_

## Goal

Create a Deployment (nginx), then inspect it with `get`, `describe` and `logs`.

## Concepts

### Deployment → ReplicaSet → Pod

- **Deployment**: what I ask for ("keep N copies of this pod template running").
  It manages ReplicaSets.
- **ReplicaSet (RS)**: makes sure the right number of pods exist. It recreates
  pods that disappear.
- **Pod**: the smallest unit Kubernetes runs. It wraps one or more containers.

Names chain together:

```
testkube                      ← Deployment
testkube-79fd485fb5           ← ReplicaSet  (suffix = pod-template-hash)
testkube-79fd485fb5-n9dzj     ← Pod         (random suffix)
```

The RS hash comes from the **pod template**. If I change the template (for example
a new image), a **new** RS appears with a new hash. The old RS is kept (scaled to 0)
so a rollback is possible.

`get` columns: `READY` = pods that pass their checks vs desired; `CURRENT` = pods
that exist. They're not the same thing. The numbers are **replicas**, not nodes.

### Pod startup events (from `describe`)

1. **Scheduled**: the **scheduler** picks a node for the pod.
2. **Pulling**: the **kubelet** (the agent on each node) starts *downloading* the image.
3. **Pulled**: the image is now *on the node*. It's not deployed yet.
4. **Created**: the container is created.
5. **Started**: the container's process is running.

Before the app container, the kubelet creates the **pod sandbox**: the pod-level
environment (network etc.), held by a tiny *pause* container. That's the "plate";
the app container is the "meal" on it.

### Stop vs delete

At the end of a session the kind node container was **stopped**, not deleted.
Stopping keeps the container's filesystem, and that includes **etcd**, the
cluster's database. So when the node started again, the cluster remembered
everything, and the same pod came back with `RESTARTS 1`.

- `RESTARTS` counts restarts of the **container**, not changes to the image.
- Deleting the node container (or `kind delete cluster`) would have wiped it all.

### Logs

- `kubectl logs <pod>`: logs of the **current** container.
- `kubectl logs <pod> --previous`: logs of the **previous** container, the one
  from before the restart.
- Logs are **files on the node**, read through the kubelet. They are **not** in
  etcd. If the node or pod goes away, so do the logs. Production clusters ship
  logs to a central system.
- If a log and `describe` disagree about timing, trust the log: `describe`'s
  `Finished` is when the kubelet *noticed*, not when it happened.

### Signals and exit codes

- A **signal** is a short message the OS sends to a process.
  **SIGTERM** = "please shut down" (the process can clean up).
  **SIGKILL** = forced stop (the process can't refuse or clean up).
- Pattern: SIGTERM first, wait a grace period, then SIGKILL.
- **Exit code 137** = 128 + 9 → killed by SIGKILL (signal 9).
- The old container showed `255 / Unknown`: nginx exited cleanly on SIGTERM, but
  the container runtime (containerd) and kubelet went down before recording it.

### Restaurant analogy

| Kubernetes | Restaurant |
|---|---|
| Cluster | The restaurant |
| Scheduler | The host who seats orders at a station |
| Kubelet | The station chef |
| etcd | The order book |
| Image | The recipe |
| Container | The meal |
| Pod | The plate |

## Commands I worked out

| Command | What it does |
|---|---|
| `kubectl create deployment testkube --image=nginx --dry-run=client -o yaml` | Previews the YAML **without** creating anything. |
| `kubectl create deployment testkube --image=nginx` | Creates the Deployment (label `app=testkube`). |
| `kubectl get deployment,pods,rs` | Lists several resource types at once. |
| `kubectl describe pod <pod>` | Full detail, including `Restart Count`, `Started`, and **Events** at the bottom. |
| `kubectl logs <pod>` | Current container's logs. |
| `kubectl logs <pod> --previous` | Previous container's logs. |
| `kubectl get pods` | `RESTARTS` column, e.g. `1 (2d ago)` = 1 restart, the last one 2 days ago. |

## Gotchas

- **Don't use `:latest` (or no tag) in production.** With `:latest` the default
  pull policy is `Always`, and you can't tell which version is actually running.
  Pin a specific tag.
- **Log timestamps are UTC.** `2026/12/01 01:40` UTC was the evening of Nov 30 in
  local time. I thought the container had restarted again. `kubectl get pods`
  showed `RESTARTS 1 (2d ago)`: it was the same restart. **Check the real state
  before concluding.**
- No request lines in the nginx logs: nothing has sent the pod traffic yet. A
  Service (Lesson 5) gives the pods a stable address.

## Open question

- nginx started exactly **8 worker processes** (`30-tune-worker-processes.sh`,
  `worker_processes auto`). What does `auto` count? (Hint: Task Manager → CPU.)
