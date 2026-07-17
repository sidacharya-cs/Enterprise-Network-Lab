# Task 5 — Monitoring & End-to-End Verification

## Objective

Configure centralized logging and time synchronization so administrators have a consistent,
correlated view of what's happening across the network, then run a full round of testing to
confirm every prior task actually works as designed.

## Steps

### 1. Configure Syslog

Centralizes log messages from all devices onto a single server:

```
logging host 192.168.1.10
logging trap debugging
```

### 2. Configure NTP

Keeps every device's clock synchronized — essential for making log timestamps and event
correlation meaningful across multiple devices:

```
ntp server 192.168.1.10
```

Verified with `show clock`:

![NTP time synchronization](../screenshots/task5-monitoring-and-verification/01-ntp-time-sync.jpeg)

### 3. Configure SNMP

Provides read-only visibility into device performance and status:

```
snmp-server community public RO
```

`public` / read-only access was used for simulation purposes; a production deployment would use
SNMPv3 with authentication and encryption instead of a plaintext community string.

### 4. End-to-end verification

| Tool / Command | Purpose | Result |
|---|---|---|
| `ping` | Reachability between VLANs | ✅ Successful where permitted, correctly blocked by ACL where denied |
| `tracert` | Path packets take across the network | ✅ Confirmed expected hop sequence |
| `show ip ospf neighbor` | OSPF adjacency | ✅ FULL state between core routers |
| `show access-lists` | ACL enforcement | ✅ Admin → Hostel denied, all else permitted |
| `show ip nat translations` | NAT/PAT translation | ✅ Internal → external mapping confirmed |
| `show vlan brief` | VLAN and port assignment | ✅ All four department VLANs active |
| `show clock` | NTP synchronization | ✅ Devices synchronized |

**Ping test — VLAN 10 (Administration) to VLAN 30 (Library) and back to VLAN 10:**

```
C:\>ping 192.168.30.2
Request timed out.
Reply from 192.168.30.2: bytes=32 time<1ms TTL=127
Reply from 192.168.30.2: bytes=32 time<1ms TTL=127
Reply from 192.168.30.2: bytes=32 time<1ms TTL=127
Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)

C:\>ping 192.168.10.2
Reply from 192.168.10.2: bytes=32 time<1ms TTL=128
Reply from 192.168.10.2: bytes=32 time<1ms TTL=128
Reply from 192.168.10.2: bytes=32 time=13ms TTL=128
Reply from 192.168.10.2: bytes=32 time<1ms TTL=128
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

![Ping test - VLAN 10 to VLAN 30](../screenshots/task5-monitoring-and-verification/02-ping-test-vlan10-to-vlan30.jpeg)

## Outcome

All planned checks passed: VLAN segmentation and inter-VLAN routing worked as designed, ACLs
correctly enforced department-to-department restrictions, NAT correctly translated outbound
traffic, OSPF formed stable adjacencies, and Syslog/SNMP/NTP confirmed centralized, time-aligned
monitoring across the network.

## Restrictions & Future Improvements

- Cisco Packet Tracer's simulation engine cannot fully replicate real-time performance under
  heavy traffic or encryption load — testing was limited to what the simulator can model.
- **Planned improvements:** Intrusion Detection/Prevention (IDS/IPS), site-to-site/remote-access
  VPNs, multi-factor authentication for admin logins, Spanning Tree Protocol (STP) tuning for
  additional redundancy, and migrating SNMP to v3 with proper authentication and encryption.

## Why This Matters

Without synchronized time and centralized logging, diagnosing an issue that spans multiple
devices (e.g. an OSPF flap or an ACL silently blocking traffic) is far harder — timestamps
won't line up and logs are scattered across each device individually. Running a full
verification pass after every configuration task — rather than assuming success — is what
actually confirms the network behaves as designed.
