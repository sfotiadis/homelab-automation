# ADR-0003: Talos Linux as node operating system, staging first

- **Status:** Accepted for staging, intended for production (not scheduled)
- **Date:** 2026-12-29

## Context

The production nodes run Ubuntu with kubeadm, configured with the Ansible playbooks in this repository, which are outdated.
The new staging cluster ([ADR-0002](0002-staging-cluster-on-the-same-host.md)) needed an operating system,
and production is supposed to move away from Ubuntu as well.

## Decision

Staging runs on [Talos Linux](https://www.talos.dev/). Production stays on Ubuntu for now and is meant to follow
once Talos has proven itself in staging.

Why Talos:

- **Declarative:** a node is completely described by its machine configuration, which fits GitOps.
- **Immutable and minimal:** no SSH, no shell, no package manager, so there is little to maintain, drift or attack.
- **Less of our own automation:** it can replace most of the Ansible playbooks for node setup and upgrades.

Lower memory usage was the original question, but not the reason. The expected saving is only a few hundred MB per node
(estimated, not measured).

Cilium and CoreDNS are managed by [homelab-gitops](https://github.com/sfotiadis/homelab-gitops), not by Talos. Talos-specific settings are in its staging folders:

- **Cilium:** reduced capabilities, and the existing cgroup mount is used.
- **local-path-provisioner:** data under `/var`, and the namespace is exempt from the stricter Pod Security default.

The Talos secrets and machine configurations give full access to the cluster. This repository is public,
so they are **not stored here**.

## Alternatives considered

- **Ubuntu with kubeadm, like production:** the best comparability between both clusters. Would be the better choice
  if production were to stay on Ubuntu.
- **Moving production first:** too risky without experience with Talos.

## Consequences

### Positive

- Talos can be learned without risk to production.
- The production migration can start from a configuration that has been tested.

### Negative / accepted trade-offs

- **Staging and production differ until production has moved.** An update can work on one operating system and fail on the other,
  and Kubernetes upgrades (`talosctl` instead of kubeadm) cannot be rehearsed for production.
- **Troubleshooting is different:** everything goes through `talosctl`, there is no shell on the node.
- **The machine configuration is not versioned yet** and has to be backed up separately.

### Follow-ups

- Test a volume from local-path-provisioner on Talos, for example with a small database.
- Decide where the machine configuration is stored encrypted.
- Before moving production: check Ceph on Talos and replace the etcd defragmentation job, which does not work there in its current form.

## When would I revisit this decision?

- Ceph or another production component cannot be run reliably on Talos.
- The production migration is dropped. Staging should then use the same operating system as production.
