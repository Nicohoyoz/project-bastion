# k3s cluster

A two-node Kubernetes cluster using k3s: one control plane and one worker. Both nodes are
VMs in the isolated Lab zone.

## Provisioning

Nodes are cloned from a base image. A clone shares its identity with the original, so each
one is reset before it joins:

1. Clone the base VM.
2. Set a unique hostname.
3. Regenerate the machine ID.
4. Apply that node's own network config
   ([netplan example](../configs/netplan/k3s-node.yaml.example)).
5. Confirm the node is reachable and its identity is unique.
6. Join the worker to the control plane with the node token
   ([k3s agent example](../configs/k3s/agent-config.yaml.example)).
7. Confirm all nodes report `Ready`.

The node token grants cluster membership, so it is treated as a secret and is never
committed.

## Limits

- **Single control plane, no high availability.** If it goes down, the cluster cannot be
  managed until it returns. A highly available version would need three control-plane nodes
  with embedded etcd.
- Both nodes share one physical host, so a second node does not protect against hardware
  failure.
- **No applications are deployed yet.** Network policies and RBAC hardening are on the
  [roadmap](../README.md#roadmap).
