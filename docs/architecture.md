# Architecture

## Host

One mini-PC runs Proxmox VE, a type-1 hypervisor. Every workload is a VM. Memory was
upgraded to fit more VMs, and resources are budgeted per VM because the host is small.

## Core VMs

| Role | Purpose |
|---|---|
| Firewall and router | OPNsense: routing between VLANs, firewall policy, DNS, DHCP |
| Domain controller | Windows Server running Active Directory |
| Windows client | Workstation joined to the domain |
| Linux workstation | General lab use |
| SIEM server | Splunk |
| Automation node | Ansible control node (Linux) |
| k3s nodes | One control plane and one worker, see [k3s](k3s.md) |

The [architecture diagram](../diagrams/architecture.md) shows which zone the main servers
sit in.

## Automation

A Linux VM acts as the Ansible control node. It uses an inventory of the Linux hosts,
connects over SSH with keys, and escalates privileges only where a task needs it.
Playbooks are written to be idempotent, so running one again changes nothing if the host
is already in the right state.

Coverage is still small. See the [example inventory and playbook](../configs/ansible).

## Operations

- **Backups:** VMs are backed up on a schedule to a network share. A restore has not been
  tested yet.
- **Remote power-on:** Wake-on-LAN is set to persist, so the host can be started remotely
  after a power loss.
- **SSH:** key-based authentication, with config aliases for each host.

## Trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| One physical host | Cheap and simple to run | Single point of failure for the whole lab |
| Virtual firewall | No extra hardware | If the hypervisor is down, so is routing between zones |
| k3s with one control plane | Fits the available memory | No high availability |
