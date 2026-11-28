# Postmortem: minikube cluster fails to start on Windows ARM64

**Date:** 2026-11-23 to 2026-11-28 · **Status:** Resolved (switched to kind) · **Blameless**

## Summary
`minikube start --driver=docker` failed twice on a Windows 11 ARM64 laptop. The
cause was an architecture mismatch: minikube only ships an x86-64 build for
Windows, and it set up amd64 components inside an ARM64 node container.

## Impact
Lesson 3 (local cluster) was blocked for one session.

## Timeline
- **11-23:** First `minikube start` fails. Only the generic "please file an issue" box was kept, so the real error was lost.
- **11-28:** Reran with `--logtostderr=true` and captured the full output.
- **11-28:** Found the error: `X Exiting due to RUNTIME_ENABLE ... crictl version ... fatal error: taggedPointerPack`.
- **11-28:** Confirmed minikube's install page and v1.39.0 release have no `windows-arm64` build.
- **11-28:** Purged minikube (`minikube delete --purge`) and created the cluster with kind instead. Success.

## Root cause
Three log lines disagreed:
1. minikube reported the host `kernelArch` as `x86_64` (it was running under x64 emulation).
2. It reused a cached image bundle with **`amd64`** in its filename.
3. Docker reported the host `Architecture` as `aarch64`.

The amd64 `crictl` inside the ARM64 node crashed with a Go runtime fatal error,
so minikube could not start the container runtime.

## Why kind worked
kind mostly tells Docker what to run. Docker is native ARM64, so it pulled the
**arm64** variant of the multi-arch `kindest/node` image, and everything inside
the node ran natively. The useful question is not only "what architecture is the
tool" but "what architecture is the software inside the node".

## Lessons learned
- **Keep the full output of failed commands.** The last few lines are usually a generic wrapper around the real error.
- **Check binary and image architecture on ARM hosts** before debugging anything else.
- **Clean up cached state** after switching builds or tools: `delete` keeps the cache, `delete --purge` doesn't.

## Follow-ups
- [ ] Uninstall the x64 minikube binary.
- [ ] Check the architecture of the leftover `kicbase` image in Docker, then remove it.
- [ ] Check whether kind and kubectl are x64 or arm64 builds.
