# Network diagram

Subnets are illustrative and do not match the lab.

![Network diagram: OPNsense between the internet and four zones with illustrative subnets](network.png)

[Mermaid source](src/network.mmd)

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
