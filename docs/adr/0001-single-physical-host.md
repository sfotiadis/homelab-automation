# ADR-0001: The homelab runs on a single physical host

- **Status:** Accepted (documented retroactively)
- **Date:** documented 2026-12-19

## Context

The homelab is a learning and testing environment that should resemble a production setup as closely as possible.
Ideally that means three physical hosts (real failure domains). Electricity, however, is the largest ongoing cost.
Power consumption is measured with a smart plug and costs are tracked in Grafana per day, week and month.

## Decision

A single physical server (Proxmox; AMD Ryzen 9 (16 core, 32 threads), 128 GB RAM, 2× HDD in RAID 1, 3 TB NVMe).
The Kubernetes nodes run as VMs on this host (3 control plane, 3 workers, see [Architecture](../../README.md#architecture)),
and Rook-Ceph runs on those nodes.
Production-like patterns (multiple nodes, replicas, Ceph `size: 3`) are reproduced at the VM level.

## Alternatives considered

- **Three physical hosts:** ideal from a technical point of view, but considerably higher power and hardware costs
  (depending on the hardware, not measured).
- **Less realism (a single Kubernetes node, Ceph `size: 1`):** saves resources, but failover, draining and replication
  could no longer be practised realistically, and that is the whole point.

## Consequences

### Positive

- Production-like operations can be practised realistically: failover, node maintenance, replication, rolling updates.
- Running costs are known and measured, not estimated.
- 128 GB of RAM are enough for a complete platform stack on one machine.

### Negative / accepted trade-offs

- **No protection against losing the host.** All data and backups live on one machine, and there is no off-site copy.
- **Ceph `size: 3` on one host:** triple storage consumption without hardware redundancy, accepted for the sake of realism.

## Failure domains

| Failure | Mitigated by | Protected? |
|---|---|---|
| Pod crash, process hangs | Replicas / failover (e.g. CloudNativePG) | yes |
| Kubernetes node VM fails / maintenance (drain) | Replicas with anti-affinity on other VMs | yes |
| Logical error (`DROP`, broken migration) | Backups with point-in-time recovery | yes |
| One HDD fails | RAID 1 | yes |
| Host outage (hardware, power supply, Proxmox upgrade) | – | **no**, downtime until repaired |
| Host lost (both disks, power surge, theft, ransomware) | – | **no**, data and backups are gone |

## When would I revisit this decision?

- The homelab holds data that exists nowhere else and whose loss would hurt → add an off-site copy.
- Electricity prices or the budget change significantly.
- More efficient hardware (e.g. three low-power mini PCs) gets close to the power draw of the single server.
