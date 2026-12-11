**@Tanvirstechlab**

- LinkedIn: <https://www.linkedin.com/in/tanvirraihan71/>
- YouTube: <https://www.youtube.com/@tanvirstechlab>
- GitHub: <https://github.com/tanvirraihan71/>

---

# MikroTik LAB 1
## OSPF Point to Point Config

***The final goal of the lab is to create an OSPF network in MikroTik with point to point addressing and point to point links. Each step is shown with both CLI commands and the equivalent WinBox procedure.***

---

## 1. Network Diagram

![OSPF topology](OSPF_topology.png)

*Figure 1: Three-router OSPF topology in Area 0*

- R1 has a loopback interface with IP: 1.1.1.1
- R2 has a loopback interface with IP: 2.2.2.2
- R3 has a loopback interface with IP: 3.3.3.3

### Addressing Plan

Point to point addressing in MikroTik uses only two IP addresses per link, and one IP can be reused on more than one link. The three links therefore need only three IP addresses, one per router. The Network field of each address holds the IP of the router at the other end of the link.

| Item | R1 | R2 | R3 |
|---|---|---|---|
| **Loopback (L0)** | 1.1.1.1/32 | 2.2.2.2/32 | 3.3.3.3/32 |
| **P2P address** | 192.168.1.1 | 192.168.1.2 | 192.168.1.3 |
| **ether1 connects to** | R2 (Network 192.168.1.2) | R1 (Network 192.168.1.1) | R1 (Network 192.168.1.1) |
| **ether2 connects to** | R3 (Network 192.168.1.3) | R3 (Network 192.168.1.3) | R2 (Network 192.168.1.2) |
| **OSPF Router ID** | 1.1.1.1 | 2.2.2.2 | 3.3.3.3 |

**Note:** R3 is cabled differently from R1 and R2. On R3, ether1 goes to R1 and ether2 goes to R2.

**Version note:** Sections 2 to 5 use RouterOS v6 syntax, as in the original lab. Check your version under System > Resources. RouterOS v7 equivalents are in Section 6.

---

## 2. IP Configuration

### Step 1: Create the loopback bridge

Create a bridge interface on each router, name it L0, and assign the loopback IP to it. Add no ports to the bridge.

**CLI**

```
[admin@R1] > /interface bridge add name=L0
[admin@R1] > /ip address add interface=L0 address=1.1.1.1/32
```

**WinBox**

1. Open Bridge, select the Bridge tab and click + (Add).
2. Set Name to L0 and click OK.
3. Open IP > Addresses and click +.
4. Set Address to 1.1.1.1/32 and Interface to L0, then click OK.

### Step 2: Configure the point to point addresses

Use the IP of the router at the other end of the link as the Network value.

**R1 — CLI**

```
/ip address add interface=ether1 address=192.168.1.1 network=192.168.1.2
/ip address add interface=ether2 address=192.168.1.1 network=192.168.1.3
```

**R2**

```
[admin@R2] > /interface bridge add name=L0
[admin@R2] > /ip address add interface=L0 address=2.2.2.2/32
[admin@R2] > /ip address add interface=ether1 address=192.168.1.2 network=192.168.1.1
[admin@R2] > /ip address add interface=ether2 address=192.168.1.2 network=192.168.1.3
```

**R3**

```
[admin@R3] > /interface bridge add name=L0
[admin@R3] > /ip address add interface=L0 address=3.3.3.3/32
[admin@R3] > /ip address add interface=ether2 address=192.168.1.3 network=192.168.1.2
[admin@R3] > /ip address add interface=ether1 address=192.168.1.3 network=192.168.1.1
```

**WinBox**

1. Open IP > Addresses and click +.
2. Set Address to the router's P2P IP (for example 192.168.1.1 on R1). It is shown as /32.
3. Set Network to the neighbor's IP and Interface to the matching port (for example Network 192.168.1.2 on ether1), then click OK.
4. Repeat for the second link. Use the values from the Addressing Plan, remembering that R3 is cabled differently.

**Expected result** (`/ip address print` on R1):

```
[admin@R1] > /ip address print
Flags: X - disabled, I - invalid, D - dynamic
 #   ADDRESS          NETWORK        INTERFACE
 0   1.1.1.1/32       1.1.1.1        L0
 1   192.168.1.1/32   192.168.1.2    ether1
 2   192.168.1.1/32   192.168.1.3    ether2
```

**Test:** ping each directly connected router from every router (Tools > Ping in WinBox, or `/ping` in the CLI) before continuing.

---

## 3. OSPF Configuration

### Step 3: Set the router ID

By default the OSPF router-id on a MikroTik router is 0.0.0.0. If it is not set manually, the router uses the lowest IP address on an active interface. It is best practice to set the router-id manually on every router for better control of the network.

**CLI**

```
[admin@R1] > /routing ospf instance print
[admin@R1] > /routing ospf instance set numbers=0 router-id=1.1.1.1
```

On R2 use router-id=2.2.2.2 and on R3 use router-id=3.3.3.3.

**WinBox**

1. Open Routing > OSPF and select the Instances tab.
2. Double-click the default instance.
3. Set Router ID to the router's loopback IP (1.1.1.1 on R1) and click OK.

### Step 4: Add the interfaces to OSPF

**CLI**

```
[admin@R1] > /routing ospf interface add interface=L0
[admin@R1] > /routing ospf interface add interface=ether1 network-type=point-to-point
[admin@R1] > /routing ospf interface add interface=ether2 network-type=point-to-point
[admin@R1] > /routing ospf interface print
```

**WinBox**

1. Open Routing > OSPF and select the Interfaces tab, then click +.
2. Set Interface to L0, leave the other fields at their defaults and click OK.
3. Click + again. Set Interface to ether1 and Network Type to point-to-point, then click OK.
4. Repeat for ether2 with Network Type point-to-point.

**Expected result:**

```
[admin@R1] > /routing ospf interface print
Flags: X - disabled, I - inactive, D - dynamic, P - passive
 #   INTERFACE    COST  PRI  NETWORK-TYPE     AUTHENTICATION
 0   L0             10    1  default          none
 1   ether1         10    1  point-to-point   none
 2   ether2         10    1  point-to-point   none
```

### Step 5: Declare the networks in Area 0

Area 0 is called "backbone" by default in MikroTik and has the ID 0.0.0.0.

**CLI**

```
[admin@R1] > /routing ospf network add network=192.168.1.0/24 area=backbone
[admin@R1] > /routing ospf network add network=1.1.1.1 area=backbone
[admin@R1] > /routing ospf network print
```

**WinBox**

1. Open Routing > OSPF and select the Networks tab, then click +.
2. Set Network to 192.168.1.0/24 and Area to backbone, then click OK.
3. Click + again. Set Network to the router's own loopback (1.1.1.1/32 on R1) and Area to backbone, then click OK.

At this point R1 should have no neighbors, because OSPF is not yet configured on the other routers:

```
[admin@R1] > /routing ospf neighbor print
(empty result)
```

### Step 6: Repeat on R2 and R3

Repeat Steps 3 to 5 on the other routers with their own values.

**R2**

```
/routing ospf instance set numbers=0 router-id=2.2.2.2
/routing ospf interface add interface=L0
/routing ospf interface add interface=ether1 network-type=point-to-point
/routing ospf interface add interface=ether2 network-type=point-to-point
/routing ospf network add network=192.168.1.0/24 area=backbone
/routing ospf network add network=2.2.2.2 area=backbone
```

**R3**

```
/routing ospf instance set numbers=0 router-id=3.3.3.3
/routing ospf interface add interface=L0
/routing ospf interface add interface=ether1 network-type=point-to-point
/routing ospf interface add interface=ether2 network-type=point-to-point
/routing ospf network add network=192.168.1.0/24 area=backbone
/routing ospf network add network=3.3.3.3 area=backbone
```

WinBox: follow the same tabs as Steps 3 to 5 (Instances, Interfaces, Networks) using the R2 or R3 values above.

---

## 4. Verification

| Check | CLI | WinBox |
|---|---|---|
| **Neighbors (state Full)** | `/routing ospf neighbor print` | Routing > OSPF > Neighbors |
| **OSPF routes (flag ADo, distance 110)** | `/ip route print where ospf` | IP > Routes |
| **Loopback reachability** | `/ping 2.2.2.2` | Tools > Ping |
| **Link-state database** | `/routing ospf lsa print` | Routing > OSPF > LSA |

On R2, the neighbor table should show R1 (router-id 1.1.1.1) in state Full. On R3, both R1 and R2 should appear as Full neighbors. All three routers form neighborships with each other.

```
[admin@R3] > /routing ospf neighbor print
 0 instance=default router-id=1.1.1.1 address=192.168.1.1 interface=ether1
   priority=1 state="Full" state-changes=4 adjacency=1m15s
 1 instance=default router-id=2.2.2.2 address=192.168.1.2 interface=ether2
   priority=1 state="Full" state-changes=4 adjacency=1m15s
```

Ping the loopback addresses of each router. They should reply. The routing table of each router should contain OSPF routes flagged ADo (Active Dynamic ospf):

```
[admin@R1] > /ip route print
Flags: X - disabled, A - active, D - dynamic,
C - connect, S - static, r - rip, b - bgp, o - ospf, m - mme,
B - blackhole, U - unreachable, P - prohibit
 #   DST-ADDRESS        PREF-SRC     GATEWAY        DISTANCE
 0 ADC 1.1.1.1/32        1.1.1.1      L0                    0
 1 ADo 2.2.2.2/32                     192.168.1.2         110
 2 ADo 3.3.3.3/32                     192.168.1.3         110
 3 ADo 192.168.1.1/32                 192.168.1.3         110
                                      192.168.1.2
 4 ADC 192.168.1.2/32    192.168.1.1  ether1                0
 5 ADC 192.168.1.3/32    192.168.1.1  ether2                0
```

**Tip:** if you add or remove a network in this topology, OSPF automatically updates the route tables of all routers. Just make sure the network is also declared under OSPF > Networks.

---

## 5. Troubleshooting

- **Stuck in Init or ExStart:** the point to point address or Network field is probably wrong, or the cabling does not match the Addressing Plan (check R3 first).
- **No neighbors at all:** confirm the interface is not passive or disabled, the area matches on both ends, and the MTU matches.
- **Loopback not learned:** make sure the loopback /32 network (v6) or the L0 interface template (v7) is declared on its own router.

---

## 6. RouterOS v7 Equivalent

RouterOS v7 has no Networks tab. OSPF is configured through Instances, Areas and Interface Templates. IP addressing is unchanged.

**CLI**

```
/routing ospf instance add name=default version=2 router-id=1.1.1.1
/routing ospf area add name=backbone area-id=0.0.0.0 instance=default
/routing ospf interface-template add area=backbone interfaces=L0 passive
/routing ospf interface-template add area=backbone interfaces=ether1,ether2 type=ptp
```

**WinBox**

1. Open Routing > OSPF > Instances, click +, set Name to default, Version to 2 and Router ID to 1.1.1.1, then click OK.
2. Select the Areas tab, click +, set Name to backbone, Area ID to 0.0.0.0 and Instance to default, then click OK.
3. Select the Interface Templates tab and click +. Set Area to backbone, Interfaces to L0, tick Passive, then click OK.
4. Click + again. Set Area to backbone, Interfaces to ether1 and Type to ptp, then click OK. Repeat for ether2.
5. Check the Neighbors tab for state Full.

On R2 and R3, use their own router-id and loopback.

---

**Congratulations! You have configured an OSPF network with MikroTik devices.**
