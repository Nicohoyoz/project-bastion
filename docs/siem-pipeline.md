# SIEM pipeline

Splunk collects three live log sources.

| Source | What it records | How it is shipped |
|---|---|---|
| OPNsense firewall | Every allow and block decision from the packet filter | Syslog |
| Windows / Active Directory | Successful and failed logons, privilege grants, account changes | Log forwarder on the domain controller |
| Suricata IDS | Signature-based intrusion detection alerts | Forwarded, then parsed |

Diagram: [SIEM data flow](../diagrams/siem-flow.md).

## Parsing

The firewall and IDS logs arrive as single lines of text. Custom field extractions turn
them into searchable fields:

- **Firewall:** action, source, destination, ports, protocol, interface
- **IDS:** signature, priority, protocol, source, destination

The [example props.conf](../configs/splunk/props.conf.example) shows the approach.

## Dashboard

One unified dashboard has a summary row (blocks, inbound scan attempts, failed logins, IDS
alerts) and a section each for Firewall, Active Directory, and IDS.

## Validation

The pipeline was checked end to end with controlled test traffic: generate a known event,
then confirm it arrives in Splunk and parses into the right fields.

## Limits

- There are **no alert rules**. Someone has to look at the dashboard.
- Test traffic shows the pipeline works. It is not evidence of catching a real attack.
- A block count is a count of blocked packets, not a count of attacks.
