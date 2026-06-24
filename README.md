# CCNA Lab 2 — Static Routing with Three Routers

> **Course:** Cisco Certified Network Associate (CCNA)
> **Tool:** Cisco Packet Tracer
> **Lab File:** `ccna_lab2.pkt`

---

## 📋 Table of Contents

- [Objective](#objective)
- [Network Topology](#network-topology)
- [IP Addressing Scheme](#ip-addressing-scheme)
- [Device Configuration](#device-configuration)
  - [R-1 Configuration](#r-1-configuration)
  - [R-2 Configuration](#r-2-configuration)
  - [R-3 Configuration](#r-3-configuration)
- [Static Routing Tables](#static-routing-tables)
- [Connectivity Verification](#connectivity-verification)
- [Key Observations](#key-observations)
- [Lessons Learned](#lessons-learned)

---

## Objective

Configure three Cisco ISR 4331 routers in a linear topology using **static routing** so that all three LAN segments (192.168.10.0/24, 192.168.20.0/24, and 192.168.30.0/24) can reach one another. Each router is connected to at least one LAN switch with end-user PCs, and routers are interconnected via serial WAN links.

---

## Network Topology

```
192.168.10.0/24          192.168.20.0/24          192.168.30.0/24
      |                        |                        |
   Switch0                  Switch1                  Switch2
   (Fa0/4)                  (Fa0/4)                  (Fa0/4)
      |                        |                        |
  [R-1]  ---Se0/1/0---12.0.0.0/8---Se0/1/0---[R-2]---Se0/1/1---23.0.0.0/8---Se0/1/1---[R-3]
  Gig0/0/0: 192.168.10.4    Gig0/0/0: 192.168.20.4    Gig0/0/0: 192.168.30.4
  Se0/1/0:  12.0.0.1        Se0/1/0:  12.0.0.2         Se0/1/1: 23.0.0.2
                             Se0/1/1: 23.0.0.1

PCs: PC0, PC1, PC2        PCs: PC3, PC4, PC5        PCs: PC6, PC7, PC8
```

---

## IP Addressing Scheme

| Device   | Interface       | IP Address      | Subnet Mask     | Description           |
|----------|----------------|-----------------|-----------------|----------------------|
| R-1      | Gig0/0/0       | 192.168.10.4    | 255.255.255.0   | LAN 1 Gateway        |
| R-1      | Serial0/1/0    | 12.0.0.1        | 255.0.0.0       | WAN Link to R-2      |
| R-2      | Gig0/0/0       | 192.168.20.4    | 255.255.255.0   | LAN 2 Gateway        |
| R-2      | Serial0/1/0    | 12.0.0.2        | 255.0.0.0       | WAN Link to R-1      |
| R-2      | Serial0/1/1    | 23.0.0.1        | 255.0.0.0       | WAN Link to R-3      |
| R-3      | Gig0/0/0       | 192.168.30.4    | 255.255.255.0   | LAN 3 Gateway        |
| R-3      | Serial0/1/1    | 23.0.0.2        | 255.0.0.0       | WAN Link to R-2      |

**PC subnets:**
- LAN 1: `192.168.10.0/24` — PC0, PC1, PC2
- LAN 2: `192.168.20.0/24` — PC3, PC4, PC5
- LAN 3: `192.168.30.0/24` — PC6, PC7, PC8

---

## Device Configuration

### R-1 Configuration

**Hostname & Interface Setup:**
```
Router> enable
Router# config terminal
Router(config)# hostname R-1

R-1(config)# interface gig0/0/0
R-1(config-if)# no shutdown
R-1(config-if)# ip address 192.168.10.4 255.255.255.0
R-1(config-if)# exit

R-1(config)# interface serial0/1/0
R-1(config-if)# no shutdown
R-1(config-if)# ip address 12.0.0.1 255.0.0.0
R-1(config-if)# exit
```

**Static Routes:**
```
R-1(config)# ip route 192.168.20.0 255.255.255.0 12.0.0.2
R-1(config)# ip route 192.168.30.0 255.255.255.0 12.0.0.2
R-1(config)# ip route 23.0.0.0 255.0.0.0 12.0.0.2
```

> All traffic leaving R-1 for remote networks is forwarded to R-2 (12.0.0.2) as the next hop.

---

### R-2 Configuration

**Hostname & Interface Setup:**
```
Router> enable
Router# config terminal
Router(config)# hostname R-2

R-2(config)# interface gig0/0/0
R-2(config-if)# no shutdown
R-2(config-if)# ip address 192.168.20.4 255.255.255.0
R-2(config-if)# exit

R-2(config)# interface serial0/1/0
R-2(config-if)# no shutdown
R-2(config-if)# ip address 12.0.0.2 255.0.0.0
R-2(config-if)# exit

R-2(config)# interface serial0/1/1
R-2(config-if)# no shutdown
R-2(config-if)# ip address 23.0.0.1 255.0.0.0
R-2(config-if)# exit
```

**Static Routes:**
```
R-2(config)# ip route 192.168.10.0 255.255.255.0 12.0.0.1
R-2(config)# ip route 192.168.30.0 255.255.255.0 23.0.0.2
```

> R-2 acts as the transit router, forwarding LAN 1 traffic back to R-1 and LAN 3 traffic forward to R-3.

---

### R-3 Configuration

**Hostname & Interface Setup:**
```
Router> enable
Router# config terminal
Router(config)# hostname R-3

R-3(config)# interface gig0/0/0
R-3(config-if)# no shutdown
R-3(config-if)# ip address 192.168.30.4 255.255.255.0
R-3(config-if)# exit

R-3(config)# interface serial0/1/1
R-3(config-if)# no shutdown
R-3(config-if)# ip address 23.0.0.2 255.0.0.0
R-3(config-if)# exit
```

**Static Routes:**
```
R-3(config)# ip route 192.168.20.0 255.255.255.0 23.0.0.1
R-3(config)# ip route 192.168.10.0 255.255.255.0 23.0.0.1
R-3(config)# ip route 12.0.0.0 255.0.0.0 23.0.0.1
```

> All remote traffic from R-3 is forwarded to R-2 (23.0.0.1) as the next hop.

---

## Static Routing Tables

### R-1 — `show ip route`

| Code | Network          | Mask  | Next Hop / Interface      |
|------|-----------------|-------|---------------------------|
| C    | 12.0.0.0/8      | /8    | Serial0/1/0 (directly connected) |
| L    | 12.0.0.1/32     | /32   | Serial0/1/0 (local)       |
| S    | 23.0.0.0/8      | /8    | via 12.0.0.2              |
| C    | 192.168.10.0/24 | /24   | GigabitEthernet0/0/0      |
| L    | 192.168.10.4/32 | /32   | GigabitEthernet0/0/0 (local) |
| S    | 192.168.20.0/24 | /24   | via 12.0.0.2              |
| S    | 192.168.30.0/24 | /24   | via 12.0.0.2              |

### R-2 — `show ip route`

| Code | Network          | Mask  | Next Hop / Interface      |
|------|-----------------|-------|---------------------------|
| C    | 12.0.0.0/8      | /8    | Serial0/1/0 (directly connected) |
| L    | 12.0.0.2/32     | /32   | Serial0/1/0 (local)       |
| C    | 23.0.0.0/8      | /8    | Serial0/1/1 (directly connected) |
| L    | 23.0.0.1/32     | /32   | Serial0/1/1 (local)       |
| S    | 192.168.10.0/24 | /24   | via 12.0.0.1              |
| C    | 192.168.20.0/24 | /24   | GigabitEthernet0/0/0      |
| L    | 192.168.20.4/32 | /32   | GigabitEthernet0/0/0 (local) |
| S    | 192.168.30.0/24 | /24   | via 23.0.0.2              |

### R-3 — `show ip route`

| Code | Network          | Mask  | Next Hop / Interface      |
|------|-----------------|-------|---------------------------|
| S    | 12.0.0.0/8      | /8    | via 23.0.0.1              |
| C    | 23.0.0.0/8      | /8    | Serial0/1/1 (directly connected) |
| L    | 23.0.0.2/32     | /32   | Serial0/1/1 (local)       |
| S    | 192.168.10.0/24 | /24   | via 23.0.0.1              |
| S    | 192.168.20.0/24 | /24   | via 23.0.0.1              |
| C    | 192.168.30.0/24 | /24   | GigabitEthernet0/0/0      |
| L    | 192.168.30.4/32 | /32   | GigabitEthernet0/0/0 (local) |

---

## Connectivity Verification

Ping tests were performed from PCs in each LAN to verify end-to-end reachability.

### From LAN 1 PC → LAN 1 Gateway & Remote Host

```
C:\>ping 192.168.10.2
Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)
Min = 1ms, Max = 8ms, Average = 3ms

C:\>ping 192.168.10.1
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
Min = 1ms, Max = 17ms, Average = 5ms
```

### From LAN 2 PC → LAN 2 Gateway & Remote Host

```
C:\>ping 192.168.20.3
Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)
Min = 1ms, Max = 1ms, Average = 1ms

C:\>ping 192.168.20.1
Packets: Sent = 4, Received = 3, Lost = 1 (25% loss)
Min = 1ms, Max = 9ms, Average = 3ms
```

> **Note:** The first packet loss (25%) observed in most pings is expected behavior in Cisco Packet Tracer. It occurs because the ARP cache is empty on the first attempt and the router drops the first ICMP packet while resolving the MAC address. Subsequent packets succeed normally.

---

## Key Observations

- **R-2 as Transit Router:** R-2 is the only router with two WAN interfaces, making it the transit point between R-1 and R-3. All inter-LAN traffic between LAN 1 and LAN 3 passes through R-2.
- **Asymmetric Routing Not Present:** All routes are configured symmetrically — the return path mirrors the forward path.
- **First-Packet Drop (ARP behavior):** The 25% packet loss on first ping is due to ARP resolution delay, not a misconfiguration. This is normal in Packet Tracer simulations.
- **WAN Subnets:** Class A addresses (12.0.0.0/8 and 23.0.0.0/8) were used for serial WAN links. In production, smaller subnets (e.g., /30) would be used to conserve address space.
- **Typos During Config:** Minor typos occurred during lab (e.g., `no shutdwon`, `cing ter`, `i route` instead of `ip route`) — all were caught and corrected immediately.

---

## Lessons Learned

1. **Static routes must be configured on ALL routers** — not just the source. R-3 must know how to reach LAN 1 just as R-1 must know how to reach LAN 3.
2. **Serial interfaces often start administratively down** — always run `no shutdown` before assigning an IP.
3. **Verify with `show ip interface brief`** before configuring routes to confirm interface status.
4. **`show ip route`** is the most important verification command for static routing labs.
5. **Always double-check next-hop IPs** — pointing a route to the wrong next hop is a common mistake that breaks reachability silently.

---

## Files

| File | Description |
|------|-------------|
| `ccna_lab2.pkt` | Cisco Packet Tracer simulation file |
| `README.md` | This documentation |

---

*Lab completed as part of CCNA studies. Topology built and tested in Cisco Packet Tracer.*
