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

```mermaid
flowchart TB
    classDef untrust fill:#3a1f1f,stroke:#e06c75,color:#fff
    classDef admin fill:#1f2a3a,stroke:#61afef,color:#fff
    classDef fw fill:#3a2f1f,stroke:#e5c07b,color:#fff
    classDef host fill:#242424,stroke:#8a8a8a,color:#eaeaea
    classDef siem fill:#1f3a2a,stroke:#98c379,color:#fff

    INET([Internet]):::untrust
    ADMIN([Remote admin]):::admin

    INET -- "inbound traffic denied by default" --> FW
    ADMIN -- "remote administration via Tailscale" --> FW

    FW{{"OPNsense Firewall<br/>default-deny - segmented VLANs"}}:::fw

    FW --> MGMT
    FW --> HOME
    FW --> LAB
    FW --> SVC

    subgraph MGMT["Management VLAN - admin (reaches all zones)"]
        OPS[Ansible control node]:::host
    end
    subgraph HOME["Home VLAN - trusted users (egress-only)"]
        USR[User devices]:::host
    end
    subgraph LAB["Lab VLAN - isolated (egress-only)"]
        DC[AD Domain Controller]:::host
        K1[k3s control-plane]:::host
        K2[k3s worker]:::host
    end
    subgraph SVC["Services VLAN - isolated (egress-only)"]
        SIEM[(Splunk SIEM)]:::siem
    end

    FW -. "firewall + IDS logs (syslog)" .-> SIEM
    DC -. "AD logs - scoped rule: 1 host / 1 port" .-> SIEM
```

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

None of the following is built yet:

1. RAG chatbot (FastAPI and a local LLM through Ollama) running on the k3s cluster
2. Offensive testing of that app and cluster: prompt injection, RBAC abuse
3. Hardening: guardrails, network policies, least-privilege RBAC, secrets management
4. Application and cluster events shipped into the SIEM
5. AWS infrastructure as code with Terraform, with cloud logs sent to the SIEM
6. GitHub Actions pipeline to test, scan, and deploy the app
7. Prometheus and Grafana for infrastructure metrics

## Repo layout

```
docs/       Architecture, segmentation, SIEM pipeline, k3s
diagrams/   Mermaid diagrams with illustrative subnets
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
