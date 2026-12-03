# Lesson 1: Docker engine running

_Date: 2026-11-23_

## Goal

Get a working container engine on the PC. Every later lesson (kind, the cluster,
building images) depends on it.

## Concepts

- **Docker client vs Docker engine.** The `docker` command is only a client. It
  sends requests to the engine (the daemon, a background service that does the
  real work of pulling images and running containers).
- **Containers need a Linux kernel.** The kernel is the core of the operating
  system that manages processes, memory and files. Linux containers use Linux kernel
  features, so on Windows Docker Desktop runs a small Linux VM through **WSL2**
  (Windows Subsystem for Linux) and the engine lives inside it.
- **Architecture matters.** This PC is **ARM64**, not x86-64. The engine reports
  `aarch64` (Linux's name for ARM64). Images and binaries must match the
  architecture, or run under emulation, which can break things (see Lesson 3).

## Commands I worked out

| Command | What it does |
|---|---|
| `docker version` | Shows the client **and** server (engine) versions. If the server part errors, the engine isn't running. |
| `docker info` | Engine details, including `Architecture` (here: aarch64) and the OS it runs on. |

Result: engine 29.9.3, aarch64.

## Gotchas

- WSL needed a reboot and a first launch of Docker Desktop before the engine came up.
- Docker Desktop ships its own (older) `kubectl` that can shadow the one installed
  with winget on PATH. Check which one runs with `(Get-Command kubectl).Source`.
