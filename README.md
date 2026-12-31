# Project Bastion

A self-hosted home lab for security and infrastructure work. One mini-PC runs every
workload as a virtual machine, behind a firewall that splits the network into isolated
zones. Logs from three sources feed a Splunk SIEM, Ansible reaches the Linux hosts, and
a small Kubernetes (k3s) cluster runs in the isolated lab zone.

This is a personal lab, not a production environment. The
[limitations](#limitations) section says what it does not do.

> **Security note:** this repo is sanitized. No live addresses, hostnames, domain names,
> or credentials are published. Subnets in the diagrams are illustrative, and values in
> angle brackets such as `<HOST>` are placeholders. See [Security](#security).

## Architecture

![Architecture diagram: OPNsense firewall routing between the Management, Home, Lab and Services VLANs, with firewall, IDS and Active Directory logs flowing to Splunk](diagrams/architecture.png)

[Mermaid source](diagrams/src/architecture.mmd)

A single host sends logs to the SIEM across zones, allowed by one scoped rule (one host,
one port). Everything else between those zones stays blocked.

| Layer | What is built | Details |
|---|---|---|
| Virtualization | Proxmox VE on one mini-PC, all workloads as VMs | [Architecture](docs/architecture.md) |
| Network | OPNsense routing four VLANs with a default-deny posture, trunked through a managed switch | [Segmentation](docs/network-segmentation.md) |
| Remote access | Tailscale mesh VPN with selective subnet routing, key-based SSH, jump-host pattern | [Segmentation](docs/network-segmentation.md#remote-access) |
| Identity | Windows Server Active Directory domain controller with a domain-joined Windows client | [Architecture](docs/architecture.md) |
| SIEM | Splunk with firewall, Active Directory, and Suricata IDS logs, plus a unified dashboard | [SIEM pipeline](docs/siem-pipeline.md) |
| Automation | Ansible control node reaching the Linux hosts over SSH | [Architecture](docs/architecture.md#automation) |
| Orchestration | Two-node k3s cluster: one control plane, one worker | [k3s](docs/k3s.md) |

More diagrams: [architecture](diagrams/architecture.md), [network](diagrams/network.md),
[SIEM data flow](diagrams/siem-flow.md).

## Skills demonstrated

- **Networking and segmentation:** VLANs and trunking, firewall rule design, default-deny
  policy, DNS and DHCP, VPN subnet routing.
- **Security monitoring:** shipping logs from three different sources, writing field
  extractions, building a dashboard, and checking the pipeline end to end with controlled
  test traffic.
- **Linux administration:** provisioning, netplan, systemd services, SSH, and
  troubleshooting from logs and service state.
- **Windows administration (lab scale):** an Active Directory domain controller and a
  domain-joined client.
- **Automation:** Ansible inventory, ad-hoc modules, privilege escalation, and idempotent
  playbooks.
- **Kubernetes:** building a multi-node k3s cluster from cloned VMs, including per-node
  identity reset and token-based join.
- **Troubleshooting method:** symptom, scope, logs, one hypothesis, fix, verify, document.
  See the [troubleshooting log](docs/TROUBLESHOOTING.md) for seven real examples.

## Limitations

- **No high availability.** The k3s cluster has a single control plane, and every VM runs
  on one physical host. Losing that host takes down the whole lab.
- **Dashboards, not alerts.** Splunk has a dashboard but no alert rules, so someone has to
  look at it to notice a problem.
- **Backups are not restore-tested.** VM backups run on a schedule to a network share, but
  I have not yet restored from one, so recovery is unproven.
- **Detection was checked with test traffic only.** That shows the pipeline works. It does
  not show that it catches real attacks.
- **Automation is at an early stage.** Ansible does not yet provision the lab, which was
  largely built by hand.
- **No applications on the cluster yet.** They are on the roadmap below.

## Roadmap

**Built**
- [x] Proxmox virtualization
- [x] OPNsense firewall + 4-VLAN segmentation (default-deny)
- [x] Tailscale remote access
- [x] Active Directory domain
- [x] Splunk SIEM — firewall + AD + Suricata IDS (dashboards)
- [x] Ansible control node
- [x] Wake-on-LAN remote boot
- [x] 2-node k3s cluster

**Planned**
- [ ] Deploy RAG chatbot (FastAPI + Ollama) on k3s
- [ ] Simulate GPU scheduling on k3s with the Run:ai fake GPU operator — fake nvidia-smi, GPU-requesting pods scheduled onto 'GPU' nodes, GPU metrics in Grafana (simulated, no real GPU)
- [ ] Attack + harden the chatbot (prompt injection, kube pentest, RBAC, network policies)
- [ ] Ship attack events into Splunk
- [ ] AWS + Terraform cloud security
- [ ] CI/CD pipeline (GitHub Actions)
- [ ] Prometheus + Grafana monitoring
- [ ] Splunk alerting (beyond dashboards)
- [ ] Backup restore test

![Built: network and VLANs, three-source SIEM, Ansible, k3s cluster. Planned: RAG chatbot on k3s, simulated GPU scheduling, attack and harden, AWS and Terraform, CI/CD and Grafana](diagrams/roadmap.png)

[Mermaid source](diagrams/src/roadmap.mmd)

## Repo layout

```
docs/       Architecture, segmentation, SIEM pipeline, k3s, troubleshooting log
diagrams/   Diagrams as images, with Mermaid source in src/
configs/    Example configs (*.example) with placeholders only
```

## Security

This repo is sanitized. It contains no live addresses, hostnames, domain names, MAC
addresses, or credentials.

- Subnets in the diagrams are illustrative and do not match the lab.
- Files in `configs/` are examples written for this repo, not exports from running systems.
- Real configs, keys, and tokens are excluded by `.gitignore`.
- Software versions and custom ports are left out on purpose.

## License

[MIT](LICENSE)
