# Task 1 — VLAN Segmentation & Basic Network Design

## Objective

Build a small, two-department network (Sales and Finance) that keeps each department's
traffic logically separated using VLANs, while still allowing controlled communication
between them — the foundational pattern that the larger campus network (Task 2) later scales
up.

## Topology

A hierarchical layout using a router, a multilayer switch, two Layer 2 access switches, PCs,
and a wireless access point.

![Basic network topology](../screenshots/task1-vlan-segmentation-basic-network/01-network-topology.jpeg)

| Device | Role |
|---|---|
| Router | Inter-VLAN routing, DHCP |
| Multilayer Switch | Higher-layer switching / trunking hub between access switches |
| L2 Access Switches | MAC-address based frame forwarding within a VLAN |
| CAT 6 Cable | Wired links throughout |

![Router](../screenshots/task1-vlan-segmentation-basic-network/02-router-device.jpeg)
![Multilayer switch](../screenshots/task1-vlan-segmentation-basic-network/03-multilayer-switch.jpeg)
![L2 switch](../screenshots/task1-vlan-segmentation-basic-network/04-l2-switch-device.jpeg)
![CAT 6 cable](../screenshots/task1-vlan-segmentation-basic-network/05-cat6-cable.jpeg)

## Steps

### 1. Create the VLANs

```
Switch(config)#vlan 10
Switch(config-vlan)#name Sales
Switch(config-vlan)#exit

Switch(config)#vlan 20
Switch(config-vlan)#name Finance
Switch(config-vlan)#exit
```

![VLAN 10 - Sales](../screenshots/task1-vlan-segmentation-basic-network/06-vlan-creation-sales.jpeg)
![VLAN 20 - Finance](../screenshots/task1-vlan-segmentation-basic-network/07-vlan-creation-finance.jpeg)

### 2. Assign access ports

```
Switch(config)#int range fa0/1-2
Switch(config-if-range)#switchport mode access
Switch(config-if-range)#switchport access vlan 10
Switch(config-if-range)#no shutdown
```

![VLAN port assignment - config 1](../screenshots/task1-vlan-segmentation-basic-network/08-vlan-ports-config-1.jpeg)
![VLAN port assignment - config 2](../screenshots/task1-vlan-segmentation-basic-network/09-vlan-ports-config-2.jpeg)

### 3. Configure trunking between switches

Trunk links carry both VLANs between the multilayer switch and each access switch, restricted
per link to the relevant VLAN:

```
Switch(config)#int fa0/3
Switch(config-if)#switchport mode trunk
Switch(config-if)#switchport trunk allowed vlan 10
Switch(config-if)#no shutdown
```

![Trunk config - VLAN 10 on switch S2](../screenshots/task1-vlan-segmentation-basic-network/10-trunk-vlan10-s2.jpeg)
![Trunk config - VLAN 20 on switch S2](../screenshots/task1-vlan-segmentation-basic-network/11-trunk-vlan20-s2.jpeg)
![Trunk config on switch S3 (802.1Q)](../screenshots/task1-vlan-segmentation-basic-network/12-trunk-s3.jpeg)

### 4. Configure DHCP pools per VLAN

```
Router(config)#ip dhcp pool Sales
Router(dhcp-config)#network 192.168.10.0 255.255.255.0
Router(dhcp-config)#default-router 192.168.10.254
Router(dhcp-config)#dns-server 8.8.8.8
```

![DHCP pool - Sales](../screenshots/task1-vlan-segmentation-basic-network/13-dhcp-pool-sales.jpeg)
![DHCP pool - Finance](../screenshots/task1-vlan-segmentation-basic-network/14-dhcp-pool-finance.jpeg)

### 5. Configure wireless security (WPA2/WPA3)

Wireless access points were configured with **WPA2** for legacy device compatibility and
**WPA3** for stronger encryption on newer devices, so roaming clients connect securely
regardless of hardware age.

![Wireless security configuration](../screenshots/task1-vlan-segmentation-basic-network/15-wireless-security-wpa.jpeg)

### 6. Enable inter-VLAN routing (RIPv2)

```
Router(config)#router rip
Router(config-router)#version 2
Router(config-router)#network 192.168.10.0
Router(config-router)#network 192.168.20.0
Router(config-router)#no auto-summary
```

### 7. Verify connectivity

```
C:\>ping 192.168.20.2
Reply from 192.168.20.2: bytes=32 time<1ms TTL=127
Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)
```

*(The first packet typically times out due to ARP resolution — expected behavior, not a
fault.)*

![Ping test - VLAN 10 to VLAN 20](../screenshots/task1-vlan-segmentation-basic-network/16-ping-test-vlan10-to-vlan20.png)

## Outcome

Sales (VLAN 10) and Finance (VLAN 20) were successfully segmented into separate broadcast
domains, connected via trunked links, assigned dynamic IP addressing via DHCP, and able to
reach each other through inter-VLAN routing — with wireless clients secured via WPA2/WPA3.

## Why This Matters

VLANs contain broadcast traffic and let departments operate independently without one
department's traffic (or a misbehaving device) affecting another — while inter-VLAN routing
still allows the controlled communication a real business needs (e.g. Finance systems talking
to shared file servers). This is the same core pattern scaled up in Task 2.
