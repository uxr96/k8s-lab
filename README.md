# k8s-lab

A hands-on Kubernetes lab, run the way a team would run a real platform repo:
everything that defines the cluster or what runs on it lives here, and every
change reaches `main` through a pull request.

## Layout

| Path | What lives there | Owner (see CODEOWNERS) |
|------|------------------|------------------------|
| `clusters/` | Cluster definitions as code, one folder per cluster | platform |
| `apps/` | One folder per application, holding its manifests | app teams |
| `docs/notes/` | Lesson notes: concepts learned, commands worked out | everyone |
| `docs/postmortems/` | Write-ups of things that broke and why | everyone |
| `.github/` | CODEOWNERS, PR template, CI workflows | platform |

## Local cluster

- Tool: [kind](https://kind.sigs.k8s.io/) with the Docker driver (Kubernetes in Docker).
- Host: Windows 11 on ARM64. minikube was ruled out. See
  `docs/postmortems/2026-11-28-minikube-arm64.md`.
- Cluster definition: `clusters/kind/kind-config.yaml`.

## Workflow

1. Branch from `main`: `<type>/<short-description>`, e.g. `feat/nginx-deployment`.
2. Commit in small, focused steps.
3. Open a PR. Fill in the template, especially **How was this tested** and **Rollback**.
4. CI (`validate-manifests`) must pass.
5. Squash-merge. Delete the branch.

`main` is protected: no direct pushes. What's on `main` is what should be running.

## Never commit

- kubeconfig files (they contain cluster credentials)
- Plain Kubernetes Secrets, `.env` files, private keys

See `.gitignore`. Secrets get their own lesson.
