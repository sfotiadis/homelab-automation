# ADR-0002: A small, permanent staging cluster on the same host

- **Status:** Accepted
- **Date:** 2026-12-29

## Context

There was only one cluster, so every update was tested in production. A broken update of Cilium, CoreDNS or an operator
affects everything that runs there.

Constraints:

- There is one physical host with 128 GB RAM, see
  [ADR-0001](0001-single-physical-host.md).
  It also runs VMs outside Kubernetes, including network services.
- The production workers had 20 GB RAM each, but peaked at 5.7–6.7 GiB over 14 days.

## Decision

A separate staging cluster runs permanently next to production: **1 control plane and 2 workers**.

| Node | RAM | vCPU | Disk |
|---|---|---|---|
| Control plane | 6 GB | 2 | 32 GB |
| Worker (2x) | 8 GB | 4 | 40 GB |

- **Purpose:** find broken component updates and try out new components. It is not a copy of production.
- **Resources:** the production workers were reduced from 20 to 14 GB. Their number stays at three, because Ceph needs three nodes.
- **Storage:** staging disks are on the SSD pool. The HDDs stay reserved for backups.
- **Scope:** it starts with cert-manager, Cilium, CloudNativePG, CoreDNS, Flux Operator, local-path-provisioner and Valkey Operator.
  Ceph, Harbor, Gitea, Loki and Grafana stay production-only.
- **Monitoring (planned):** a small Prometheus in staging, added to the production Grafana as a second data source.
  There will be no second Grafana, and staging metrics are not written to the production Prometheus.
- **Isolation:** own control plane, node addresses and SOPS key ([homelab-gitops ADR-0005](https://github.com/sfotiadis/homelab-gitops/blob/main/docs/adr/0005-one-sops-key-per-cluster.md)).
  MetalLB needs its own IP range and external-dns its own owner ID before they are enabled in staging.

## Alternatives considered

- **3 control planes + 3 workers, like production:** about 30 GB RAM. Would leave too little for the host and the other VMs.
- **3 combined nodes (control plane and worker):** similar RAM and would allow etcd failover tests, but more complex to set up.
  Not needed for testing component updates.
- **k3s:** brings its own CNI, ingress, DNS and load balancer, and upgrades differently. A successful test would say less about production.
- **Minikube:** meant for local development, not for a permanent cluster on several VMs.
- **Starting staging only when needed:** would have needed the RAM at the same time as the unreduced production workers.

## Consequences

### Positive

- Updates of shared components can be tested before they reach production.
- Staging is disposable: its workloads are defined in [homelab-gitops](https://github.com/sfotiadis/homelab-gitops).

### Negative / accepted trade-offs

- **No high availability in staging:** when the control plane restarts, the API and Flux are unavailable.
- **Not tested in staging:** etcd failover, upgrades with several control planes, Ceph and everything that is production-only.
- **No S3 storage in staging:** PostgreSQL backups cannot be tested there yet.
- **Same host:** staging does not protect against hardware failure and competes with production for CPU, RAM and disk I/O.
- The production workers have less headroom for new components.

## When would I revisit this decision?

- An update breaks production although it worked in staging.
- Ceph or control plane upgrades need to be rehearsed (add nodes, at least temporarily).
- The host runs short of memory, or a second host becomes available.
