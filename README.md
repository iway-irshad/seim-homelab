# Splunk SIEM Homelab

A personal cybersecurity home lab built to practise SIEM fundamentals, Windows log collection, endpoint forwarding, virtualization, Linux administration and private network connectivity.

## Architecture

![Splunk SIEM Homelab Architecture](diagrams/architecture.png)

## Log Collection Flow

![Windows Log Collection Flow](diagrams/log-collection-flow.png)

## Lab Components

| Component | Configuration |
|---|---|
| Physical host | Windows 11 |
| Virtualization | VMware Workstation |
| SIEM server | Ubuntu Server 24.04.5 LTS VM |
| SIEM platform | Splunk Enterprise 10.6.1.1 |
| Endpoint | Separate Windows 11 machine |
| Forwarder | Splunk Universal Forwarder |
| Private networking | Tailscale on all three systems |
| VM adapters | Adapter 1: Bridged; Adapter 2: NAT |
| Remote access | SSH, RDP and Splunk Web |

## Data Flow

The Windows endpoint has Splunk Universal Forwarder installed. Its configured destination is the Ubuntu Server VM's Tailscale IP. Splunk Enterprise runs inside that VM.

**Verification note:** The receiver settings, port, selected index, configured event channels and successful event indexing still need to be verified and documented. The diagram describes the intended collection path, not proof of successful ingestion.

## Basic SPL Examples

Replace placeholders with the actual index and endpoint name:

```spl
index=<your_index> host="<endpoint_name>"
| sort - _time
| table _time host source sourcetype _raw
```

```spl
index=<your_index> host="<endpoint_name>"
| stats count by source sourcetype
| sort - count
```

```spl
index=<your_index> host="<endpoint_name>"
| timechart span=1h count
```

## Skills Practised

- Splunk Enterprise and Universal Forwarder fundamentals
- Windows and Ubuntu Server administration
- VMware virtualization and Bridged/NAT networking
- Tailscale private networking
- SSH and RDP remote access
- Basic SPL searches and log review
- Connectivity troubleshooting

## Repository Structure

```text
splunk-siem-homelab/
├── README.md
├── docs/
│   └── Splunk_SIEM_Homelab_Project_Report.pdf
├── diagrams/
│   ├── architecture.png
│   └── log-collection-flow.png
├── screenshots/
│   ├── splunk-web/
│   ├── ubuntu-server/
│   └── universal-forwarder/
└── spl/
    └── example-searches.spl
```

## Security and Privacy

Before publishing, remove passwords, tokens, Tailscale authentication keys, personal identifiers, sensitive logs and unredacted configuration values. Do not upload complete configuration directories.

## Author

**Md Irshad** | BCA Graduate | Aspiring SOC Analyst L1
