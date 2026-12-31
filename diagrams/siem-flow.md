# SIEM data flow

```mermaid
flowchart LR
    fw[OPNsense firewall] -->|syslog| splunk
    dc[AD domain controller] -->|log forwarder| splunk
    ids[Suricata IDS] -->|forwarded alerts| splunk
    subgraph splunk[Splunk]
        idx[Indexes] --> fx[Field extractions] --> dash[Unified dashboard]
    end
    dash --> person[Reviewed by hand<br/>no alert rules yet]
```
