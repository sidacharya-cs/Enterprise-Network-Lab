# Task 3 — NAT Configuration for Internet Access

## Objective

Allow every internal VLAN device — across all four departments — to reach the simulated
internet using a single public IP address, without exposing internal private addressing
directly to the outside network.

## Steps

### 1. Define inside/outside interface roles on Core Router 1

```
interface g0/0
 ip address 200.1.1.2 255.255.255.0
 ip nat outside
 no shutdown

interface g0/1
 ip address 192.168.1.1 255.255.255.0
 ip nat inside
 no shutdown
```

- `g0/0` faces the simulated internet → marked **NAT outside**
- `g0/1` faces the internal VLAN network → marked **NAT inside**

### 2. Configure NAT overload (PAT)

```
access-list 1 permit 192.168.0.0 0.0.255.255
ip nat inside source list 1 interface g0/0 overload
```

This allows the entire `192.168.0.0/16` internal address space (covering all four department
VLANs) to be translated through the single public IP bound to `g0/0`.

![NAT and OSPF configuration on Core Router 1](../screenshots/task3-nat-configuration/01-nat-and-ospf-config-core-router1.jpeg)

### 3. Verify translations

```
Router#show ip nat translations
```

Confirmed that internal private addresses were correctly mapped to the outside public address
whenever a device initiated outbound traffic.

## Outcome

All internal VLAN devices could reach outside resources through NAT overload on a single
public-facing IP, with internal addressing never exposed directly to the simulated internet.

## Challenges Faced

**NAT not translating addresses initially** — traced back to the inside/outside interface roles
not being applied correctly; resolved by re-verifying the `ip nat inside` / `ip nat outside`
assignments on the correct physical interfaces.

## Why This Matters

NAT/PAT is what lets an entire private network share a small number (often just one) of public
IP addresses — critical given how limited IPv4 address space is. It also adds a layer of
security by design: internal hosts are never directly addressable from outside the network,
since only the router's public-facing address is visible externally.
