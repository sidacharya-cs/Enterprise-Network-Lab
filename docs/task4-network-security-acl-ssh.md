# Task 4 — Network Security: ACLs, Port Security & SSH

## Objective

Apply layered security controls across the campus network: restrict which departments can talk
to each other, prevent unauthorized devices from joining the network at the access layer, and
lock down remote administrative access.

## Steps

### 1. Restrict inter-department traffic with an ACL

The Administration VLAN (10) should not be able to reach the Hostel VLAN (40), while all other
traffic remains permitted:

```
access-list 100 deny ip 192.168.10.0 0.0.0.255 192.168.40.0 0.0.0.255
access-list 100 permit ip any any

interface vlan 10
 ip access-group 100 in
```

Verified with `show access-lists`:

![ACL 100 - show access-lists output](../screenshots/task4-network-security-acl-ssh/02-acl-show-access-lists.jpeg)

> **Lesson learned:** ACL rule *order* matters — the `deny` statement must be evaluated before
> the general `permit` statement, or the deny is never reached. An early misconfiguration
> (wrong wildcard mask + rule order) blocked more traffic than intended and required
> re-verification against the design.

### 2. Configure port security on access switches

Each access port is restricted to a single known device using sticky MAC learning:

```
interface fa0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security mac-address sticky
```

If an unauthorized device is plugged into a secured port, its traffic is **restricted** (not
shut down), keeping the port available for the legitimate device once reconnected.

### 3. Enforce SSH-only remote administration

Telnet was disabled in favor of SSH so administrative sessions are encrypted:

```
hostname Router1
ip domain-name campus.local
username admin secret admin123
enable secret cisco
crypto key generate rsa

line vty 0 4
 login local
 transport input ssh
```

![Router1 SSH + RSA key configuration](../screenshots/task4-network-security-acl-ssh/01-router1-ssh-rsa-config.jpeg)

> ⚠️ The passwords shown above (`cisco`, `admin123`) are lab-only values used purely to
> demonstrate the SSH configuration workflow inside Packet Tracer. They are not production
> credentials and should never be reused on a real device.

## Challenges Faced

**SSH access failing initially** — resolved by generating RSA keys and setting a domain name,
both of which are prerequisites Cisco IOS requires before SSH can be enabled on a device.

## Outcome

- Administration → Hostel traffic is blocked while all legitimate inter-department traffic
  still flows.
- Access ports only accept their originally-learned device; unauthorized devices are
  restricted.
- All administrative sessions are encrypted via SSH; Telnet is disabled.

## Why This Matters

Defense works best in layers: VLANs contain traffic, ACLs enforce which departments may
legitimately reach each other, port security stops unauthorized devices from ever joining the
network at the edge, and SSH protects the administrative plane itself. Losing any single layer
(e.g. leaving Telnet open) undermines the value of the others.
