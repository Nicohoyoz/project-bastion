# Network segmentation

OPNsense routes between four VLANs. A managed switch carries them over a trunk. The switch
is kept off the public internet by design.

The goal is containment: a compromised machine in one zone should not be able to reach the
others.

## Zones

| Zone | Can start connections to | Purpose |
|---|---|---|
| Home | Internet only | Everyday devices |
| Lab | Internet only | Experiments and the k3s cluster |
| Services | Internet only | Shared lab services |
| Management | All zones | Administration |

## Policy

- **Default deny.** Traffic passes only where a rule allows it.
- **Lab and Services are isolated.** Their baseline is internet egress only, with no
  access to other zones or to management.
- **Management is the only zone with broad reach.**
- **Inbound traffic from the internet is denied by default; remote administration via
  Tailscale.**
- **Least privilege across zones.** A single host sends logs to the SIEM across zones,
  allowed by one scoped rule (one host, one port).

DNS and DHCP are served from the firewall.

## Remote access

Remote administration goes through Tailscale, a mesh VPN, not forwarded ports.

- Subnet routes are advertised selectively, so admin devices can reach only the internal
  zones that were chosen.
- SSH uses keys. A jump host is used to reach isolated zones.

See the [example SSH config](../configs/ssh/config.example) for the jump pattern and the
[network diagram](../diagrams/network.md) for the layout.
