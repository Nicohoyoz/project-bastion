# Network diagram

Subnets are illustrative and do not match the lab.

```mermaid
flowchart TB
    net((Internet)) -->|inbound denied by default| fw
    admin[Admin device] -. Tailscale .-> fw
    fw[OPNsense<br/>default deny between zones]
    fw --- home[Home<br/>10.0.1.0/24]
    fw --- lab[Lab<br/>10.0.2.0/24]
    fw --- svc[Services<br/>10.0.3.0/24]
    fw --- mgmt[Management<br/>10.0.4.0/24]
    lab --- cp[k3s control plane]
    lab --- wk[k3s worker]
```

## Who can start a connection to whom

This is the baseline policy. On top of it, a single host sends logs to the SIEM across
zones, allowed by one scoped rule (one host, one port).

| From | Internet | Home | Lab | Services | Management |
|---|---|---|---|---|---|
| **Home** | Yes | n/a | No | No | No |
| **Lab** | Yes | No | n/a | No | No |
| **Services** | Yes | No | No | n/a | No |
| **Management** | Yes | Yes | Yes | Yes | n/a |
| **Internet** | n/a | No | No | No | No |
