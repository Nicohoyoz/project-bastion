# Architecture diagram

Zones and roles only. No live addresses or hostnames are shown.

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
