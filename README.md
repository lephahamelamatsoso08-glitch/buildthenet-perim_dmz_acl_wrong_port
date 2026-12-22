[Completion summary and commands](COMPLETION.md)

# Portal and DMZ app unreachable after a DMZ rule rewrite

_Incident response · HTTPS · ICMP · SSH · HTTP_

**Status: Verified.** Completed on 2026-12-22; every requirement was machine-checked against the network built in BuildTheNet and passed.

Snapshot taken 2026-12-22. Built in a simulation — no physical or production equipment was involved.

## Scenario

ATL-DMZ-Web is reachable on HTTPS from the office and from the internet · Preserve diagnostic ping to the DMZ. Block SSH and plain HTTP

## Requirements

| # | Requirement | Status | Checked by |
|---|---|---|---|
| 1 | ATL-DMZ-Web answers HTTPS and ping. SSH and plain HTTP stay blocked. | Passed | Sandbox check |

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| ATL-RTR-EDGE | Gi0/0 | 10.32.0.1/24 | 255.255.255.0 | routed |  |
| ATL-RTR-EDGE | Gi0/1 | 172.16.86.1/24 | 255.255.255.0 | routed |  |
| ATL-RTR-EDGE | Gi0/2 | 203.0.113.218/29 | 255.255.255.248 | routed |  |
| ATL-ISP-Gateway | Gi0/0 | 203.0.113.217/29 | 255.255.255.248 | routed |  |
| ATL-ISP-Gateway | Lo0 | 8.8.8.8/32 | 255.255.255.255 | routed |  |
| ATL-ISP-Gateway | Lo1 | 198.51.100.141/32 | 255.255.255.255 | routed |  |
| ATL-Office-PC-1 | Fa0 | 10.32.0.31/24 | 255.255.255.0 | VLAN 1 | 10.32.0.1 |
| ATL-Office-PC-2 | Fa0 | 10.32.0.82/24 | 255.255.255.0 | VLAN 1 | 10.32.0.1 |
| ATL-DMZ-Web | Fa0 | 172.16.86.50/24 | 255.255.255.0 | routed | 172.16.86.1 |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. <removed>

- [ATL-RTR-EDGE](configs/ATL-RTR-EDGE.txt)
- [ATL-SW-OFFICE](configs/ATL-SW-OFFICE.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/live)
