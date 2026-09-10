# Ono-Sendai Kubernetes

> Kubernetes is not a command namespace inside Ono. It is a system Ono can understand.

`ono-plugin-kubernetes` is the Kubernetes provider for [Ono-Sendai](https://github.com/godspeed-you/ono-sendai),
a KUANG/11 package. It speaks HTTPS to the API server itself, with no `kubectl` anywhere in the
path. It turns every kind the cluster serves into typed objects, and it puts the cluster into the
same geography that `look`, `near`, `enter` and `follow` already walk.

```text
local://~ > install plugin kubernetes
local://~ > get k8s-cluster | select name reachable server_version effective_identity
local://~ > get k8s-pod --all_namespaces | where restarts > 0 | sort restarts desc
local://~ > get k8s-cluster | enter
```

## Pages

- **[User Guide](User-Guide)** — from nothing to working inside a cluster: install, kubeconfig,
  reading, entering the cluster as a place, investigating, changing, cloud login helpers, a
  playground cluster, troubleshooting, and the rough edges.
- **[Reference](Reference)** — every noun, option, permission, relation id, error code and limit.

## Elsewhere

- [Releases](https://github.com/godspeed-you/ono-sendai-kubernetes/releases) — the `.deb` and `.rpm`
- [README](https://github.com/godspeed-you/ono-sendai-kubernetes#readme) — building, verifying the package, compatibility
- [`docs/coverage.md`](https://github.com/godspeed-you/ono-sendai-kubernetes/blob/main/docs/coverage.md) — what is and is not built
- [Issues](https://github.com/godspeed-you/ono-sendai-kubernetes/issues)
- [Ono-Sendai wiki](https://github.com/godspeed-you/ono-sendai/wiki) — the shell itself, and
  [Plugins (KUANG/11)](https://github.com/godspeed-you/ono-sendai/wiki/Plugins-KUANG-11) for how
  plugins are installed, trusted and granted permissions
