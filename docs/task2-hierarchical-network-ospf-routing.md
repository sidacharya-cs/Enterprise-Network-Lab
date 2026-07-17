# Task 2 — Hierarchical Campus Network & OSPF Routing

## Objective

Scale the VLAN pattern from Task 1 into a full three-tier hierarchical campus network
supporting four departments, with dynamic routing (OSPF) and redundant core routers so the
network can converge automatically if a link or device fails.

## Topology

**Core Layer** — two redundant routers forming the backbone and internet edge.
**Distribution Layer** — two Layer 3 (multilayer) switches handling inter-VLAN routing.
**Access Layer** — four Layer 2 switches, one per department.

![Hierarchical campus network topology](../screenshots/task2-hierarchical-network-ospf-routing/01-network-topology.png)

## Department VLAN Plan

| VLAN | Department | Subnet |
|------|------------|--------|
| 10 | Administration | 192.168.10.0/24 |
| 20 | Academic | 192.168.20.0/24 |
| 30 | Library | 192.168.30.0/24 |
| 40 | Hostel | 192.168.40.0/24 |

## Steps

### 1. Create VLANs and enable inter-VLAN routing on the distribution switches

```
vlan 10
 name Administration
vlan 20
 name Academic
vlan 30
 name Library
vlan 40
 name Hostel

ip routing
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
interface vlan 20
 ip address 192.168.20.1 255.255.255.0
interface vlan 30
 ip address 192.168.30.1 255.255.255.0
interface vlan 40
 ip address 192.168.40.1 255.255.255.0
```

![VLAN creation and inter-VLAN routing config](../screenshots/task2-hierarchical-network-ospf-routing/02-vlan-and-intervlan-routing-config.jpeg)

Verified with `show vlan brief`:

![show vlan brief output](../screenshots/task2-hierarchical-network-ospf-routing/03-show-vlan-brief.jpeg)

### 2. Configure OSPF on the core routers

OSPF was chosen over RIPv2 for the campus network because it converges faster after topology
changes and scales better as departments/devices are added — important given the redundant
dual-core-router design.

**Core Router 1:**
```
router ospf 1
 router-id 1.1.1.1
 network 192.168.0.0 0.0.255.255 area 0
 network 200.1.1.0 0.0.0.255 area 0
```

![OSPF configuration on Core Router 1](../screenshots/task2-hierarchical-network-ospf-routing/04-ospf-config-core-router1.jpeg)

**Core Router 2** additionally advertises the inter-router redundancy link:
```
router ospf 1
 router-id 2.2.2.2
 network 192.168.0.0 0.0.255.255 area 0
 network 200.1.1.0 0.0.0.255 area 0
 network 10.10.10.0 0.0.0.255 area 0
```

### 3. Verify OSPF neighbor adjacency

```
Router#show ip ospf neighbor

Neighbor ID   Pri   State           Dead Time   Address       Interface
2.2.2.2       1     2WAY/DROTHER... FULL        10.10.10.2    GigabitEthernet0/2
```

![OSPF neighbor output - FULL adjacency](../screenshots/task2-hierarchical-network-ospf-routing/05-ospf-neighbor-output.jpeg)

## Outcome

Four department VLANs were created and routed at the distribution layer, and OSPF formed a
stable **FULL** neighbor adjacency between the two core routers — confirming that routing
updates would propagate correctly and that the redundant core design would converge on its own
if one router or link went down.

## Challenges Faced

**OSPF neighbors not forming initially** — resolved by verifying that interface IPs sat in the
same subnet and that the OSPF `network` statements matched the interfaces actually in use.

## Why This Matters

A three-tier hierarchical design (core/distribution/access) is the standard pattern for
networks that need to scale beyond a handful of devices — it isolates faults to a single layer,
makes troubleshooting more tractable, and lets each layer be upgraded or made redundant
independently. OSPF's dynamic convergence is what makes the redundant core routers actually
useful in practice, rather than just two static, disconnected paths.
