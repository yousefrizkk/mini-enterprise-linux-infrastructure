# Network Design

| Item | Value |
|---|---|
| VMware network | VMnet9 NAT |
| Subnet | 192.168.20.0/24 |
| Gateway | 192.168.20.2 |
| Windows host adapter | 192.168.20.1 |
| IPA01 | 192.168.20.10 |
| FILE01 | 192.168.20.20 |
| WEB01 | 192.168.20.30 |
| DNS domain | corp.test |

The Windows host has multiple virtual adapters. The relevant adapter for this lab is VMware Network Adapter VMnet9 (`192.168.20.1`). Other host adapters belong to separate virtual networks and are not part of this lab subnet.
