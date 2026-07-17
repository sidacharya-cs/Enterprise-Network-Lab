# Cisco Packet Tracer – VLAN Segmentation, Hierarchical Routing & Network Security Lab

A hands-on network infrastructure lab built in **Cisco Packet Tracer**, covering VLAN segmentation, inter-VLAN routing, a scaled hierarchical (core/distribution/access) campus design, dynamic routing with **OSPF**, **NAT** for internet access, and a layered security and monitoring stack (**ACLs, port security, SSH, SNMP, Syslog, NTP**).

The goal of this lab was to simulate real network-engineering growth end-to-end — starting from a small two-department VLAN network and scaling it into a four-department hierarchical campus network with redundancy, dynamic routing, and centralized security/monitoring.

## Lab Environment

| Component | Detail |
|---|---|
| Simulator | Cisco Packet Tracer |
| Routing Protocols | RIPv2 (basic network), OSPF (campus network) |
| Core Devices | 2x Core Routers, 2x Multilayer (Distribution) Switches, L2 Access Switches |
| Departments / VLANs | Sales, Finance (basic) · Administration, Academic, Library, Hostel (campus) |
| Addressing | DHCP-assigned client IPs, NAT-overloaded internet access |
| Security Stack | ACLs, Port Security, SSH, WPA2/WPA3 |
| Monitoring Stack | SNMP (read-only), Syslog, NTP |

## Architecture Overview

```
                     ┌────────────────────────────┐
                     │     Simulated Internet       │
                     └───────────┬──────────────────┘
                                 │
                     ┌───────────┴──────────────────┐
                     │        Core Layer             │
                     │  Router 1 (OSPF + NAT)        │
                     │  Router 2 (OSPF + Redundancy) │
                     └───────────┬──────────────────┘
                                 │
                     ┌───────────┴──────────────────┐
                     │     Distribution Layer        │
                     │  2x Multilayer (L3) Switches  │
                     │  Inter-VLAN Routing            │
                     └───────────┬──────────────────┘
                                 │
                     ┌───────────┴──────────────────┐
                     │        Access Layer           │
                     │  L2 Switches per Department    │
                     │  VLAN 10 Administration        │
                     │  VLAN 20 Academic               │
                     │  VLAN 30 Library                │
                     │  VLAN 40 Hostel                 │
                     └────────────────────────────────┘
```

## Tasks Completed

### Task 1 — VLAN Segmentation & Basic Network Design
- Designed a small two-department network (**Sales** VLAN 10, **Finance** VLAN 20) using a router, a multilayer switch, and Layer 2 access switches, following a hierarchical layout from the ground up.
- Created and named VLANs, assigned access ports, and configured **802.1Q trunk links** between switches, restricting each trunk to its relevant VLAN.
- Enabled **inter-VLAN routing** on the router and configured **RIPv2** so Sales and Finance could reach each other and share routes dynamically.
- Configured **DHCP pools** per VLAN so client devices received IP addresses, gateway, and DNS automatically.
- Configured **WPA2/WPA3** wireless security for roaming devices.
- Verified connectivity with `ping` between VLANs.

📁 [`screenshots/task1-vlan-segmentation-basic-network/`](./screenshots/task1-vlan-segmentation-basic-network) · 📄 [Full write-up](./docs/task1-vlan-segmentation-basic-network.md)

### Task 2 — Hierarchical Campus Network & OSPF Routing
- Scaled the design into a full **three-tier hierarchical network** (Core / Distribution / Access) supporting four departments: **Administration, Academic, Library, Hostel**.
- Created department VLANs on the distribution-layer Layer 3 switches and enabled **inter-VLAN routing**.
- Configured **OSPF (area 0)** on two redundant core routers so routing information is shared and updated dynamically, with automatic convergence if a link or router fails.
- Verified OSPF neighbor adjacency (`show ip ospf neighbor`) reaching **FULL** state between the two core routers.

📁 [`screenshots/task2-hierarchical-network-ospf-routing/`](./screenshots/task2-hierarchical-network-ospf-routing) · 📄 [Full write-up](./docs/task2-hierarchical-network-ospf-routing.md)

### Task 3 — NAT Configuration for Internet Access
- Configured **NAT overload (PAT)** on Core Router 1's internet-facing interface so all internal, privately-addressed VLAN devices can share a single public IP address to reach outside resources.
- Defined `ip nat inside` / `ip nat outside` interface roles and a standard access list permitting the internal `192.168.0.0/16` range to be translated.
- Verified translations with `show ip nat translations`.

📁 [`screenshots/task3-nat-configuration/`](./screenshots/task3-nat-configuration) · 📄 [Full write-up](./docs/task3-nat-configuration.md)

### Task 4 — Network Security: ACLs, Port Security & SSH
- Applied an **extended ACL** to deny traffic from the Administration VLAN to the Hostel VLAN while permitting all other inter-department traffic — a practical example of least-privilege segmentation between departments.
- Configured **port security** on access switches (max 1 MAC per port, sticky learning, violation = restrict) to block unauthorized devices at the edge.
- Disabled **Telnet** in favor of **SSH** for remote administration, generating RSA keys and requiring local login authentication for encrypted management sessions.

📁 [`screenshots/task4-network-security-acl-ssh/`](./screenshots/task4-network-security-acl-ssh) · 📄 [Full write-up](./docs/task4-network-security-acl-ssh.md)

### Task 5 — Monitoring & End-to-End Verification
- Configured **Syslog** to centralize log messages from all devices onto a single server for easier auditing.
- Configured **NTP** so every device's clock stays synchronized — essential for making timestamps and log correlation meaningful across the network.
- Configured **SNMP** (read-only community) for basic device performance and status monitoring.
- Ran full end-to-end verification across both networks using `ping`, `tracert`, `show vlan brief`, `show ip ospf neighbor`, `show access-lists`, and `show ip nat translations`.

📁 [`screenshots/task5-monitoring-and-verification/`](./screenshots/task5-monitoring-and-verification) · 📄 [Full write-up](./docs/task5-monitoring-and-verification.md)

## Skills Demonstrated
- VLAN design, 802.1Q trunking, and inter-VLAN routing
- Hierarchical (core/distribution/access) network design and scaling
- Dynamic routing protocol configuration (RIPv2, OSPF) and redundancy
- NAT/PAT configuration for shared internet access
- DHCP scope and option design for automatic client addressing
- Layered security: ACLs, port security, SSH, WPA2/WPA3
- Network monitoring and time synchronization (SNMP, Syslog, NTP)
- Systematic testing and verification using Cisco IOS `show` commands

## Notes
This lab was built entirely in Cisco Packet Tracer for learning purposes and does not represent a production network. Passwords shown in configuration examples (e.g. `cisco`, `admin123`) are simulation-only values and are never intended for real-world use. Screenshots are organized by task under [`screenshots/`](./screenshots), and detailed step-by-step write-ups (including exact commands and configuration values used) are in [`docs/`](./docs).
