# Spine-Leaf Data Center Topology (GNS3 & FRR)

A simulated data center network built in **GNS3** based on a modern **Spine-Leaf architecture** (Clos topology) using **FRRouting (FRR)** and **OSPF** for dynamic routing, ECMP load balancing, and redundancy.

---

## Topology & Architecture

![Spine-Leaf Topology Overview](context/overview-12-29204229.png) 

### Design Choices

To simulate modern Layer 3 data center switches without heavy virtual switch images, each Leaf rack uses a combination of:

* **FRR Router (Layer 3):** Handles the default gateway for the rack and OSPF routing up toward the Spine layer.
* **Virtual Ethernet Switch (Layer 2):** Connects all clients/servers (`VPCS`) locally within the rack.

All Leaf nodes are fully connected (*full-mesh*) to three Spine nodes (`Spine1`–`Spine3`). This provides predictable latency and **redundancy** – if a Spine node goes down, traffic is automatically rerouted via the remaining Spines without interruption.

---

## IP Addressing Plan & Port Schema

The network uses **VLSM (Variable Length Subnet Masking)** to clearly separate server subnets (`/24`) from the point-to-point links between Leaf and Spine nodes (`/30`).

### 1. Downward toward clients / servers (Leaf ↔ Switch ↔ VPCS)

| Rack / Leaf | Subnet | Gateway (`eth0`) | Client Addresses (`VPCS`) |
| :--- | :--- | :--- | :--- |
| **Leaf1** | `10.1.1.0/24` | `10.1.1.1/24` | `10.1.1.11` – `10.1.1.13` |
| **Leaf2** | `10.1.2.0/24` | `10.1.2.1/24` | `10.1.2.11` – `10.1.2.13` |
| **Leaf3** | `10.1.3.0/24` | `10.1.3.1/24` | `10.1.3.11` – `10.1.3.13` |
| **Leaf4** | `10.1.4.0/24` | `10.1.4.1/24` | `10.1.4.11` – `10.1.4.13` |
| **Leaf5** | `10.1.5.0/24` | `10.1.5.1/24` | `10.1.5.11` – `10.1.5.13` |

### 2. Upward toward the Spine layer (`/30` Point-to-Point)

Each Spine has its own address block identified by the third octet (`10.255.S.x/30`, where `S` is the Spine number). Each Leaf is always assigned an **odd** address, and the Spine gets the **even** address immediately following it.

| Leaf | `eth1` ↔ `Spine1` (`10.255.1.x/30`) | `eth2` ↔ `Spine2` (`10.255.2.x/30`) | `eth3` ↔ `Spine3` (`10.255.3.x/30`) |
| :--- | :--- | :--- | :--- |
| **Leaf1** | `.1` ↔ `eth0` (`.2`) | `.1` ↔ `eth0` (`.2`) | `.1` ↔ `eth0` (`.2`) |
| **Leaf2** | `.5` ↔ `eth1` (`.6`) | `.5` ↔ `eth1` (`.6`) | `.5` ↔ `eth1` (`.6`) |
| **Leaf3** | `.9` ↔ `eth2` (`.10`) | `.9` ↔ `eth2` (`.10`) | `.9` ↔ `eth2` (`.10`) |
| **Leaf4** | `.13` ↔ `eth3` (`.14`) | `.13` ↔ `eth3` (`.14`) | `.13` ↔ `eth3` (`.14`) |
| **Leaf5** | `.17` ↔ `eth4` (`.18`) | `.17` ↔ `eth4` (`.18`) | `.17` ↔ `eth4` (`.18`) |

---

## Routing (OSPF Area 0)

All Leaf and Spine nodes run **OSPF Area 0** via `vtysh` in FRR.

Example configuration for **Leaf1**:

```text
configure terminal
router ospf
 network 10.1.1.0/24 area 0
 network 10.255.1.0/30 area 0
 network 10.255.2.0/30 area 0
 network 10.255.3.0/30 area 0
end
write memory
```

Example configuration for **Spine1**:

```text
configure terminal
router ospf
 network 10.255.1.0/30 area 0
 network 10.255.1.4/30 area 0
 network 10.255.1.8/30 area 0
 network 10.255.1.12/30 area 0
 network 10.255.1.16/30 area 0
end
write memory
```

---

## Verification & Failover Test

### 1. OSPF Neighbors (`Full`)

Verify that each Spine has full OSPF adjacency with all five Leaf nodes:

```text
show ip ospf neighbor
```

<img src="context/2026-12-2920-58-07-ezgif.com-crop.gif" alt="OSPF Neighbors" width="800">

### 2. Routing Table & ECMP

Verify that a Leaf has learned routes to the other racks via all three Spines:

```text
show ip route ospf
```

### 3. Redundancy Test (Failover)

To verify fault tolerance, `Spine1` was powered down while a continuous `ping` was running between `PC1` (`10.1.1.11`) and `PC15` (`10.1.5.13`). OSPF quickly converged, and traffic continued to flow via `Spine2` and `Spine3`.

![Failover Ping Test](context/2026-12-2921-18-36-ezgif.com-video-to-gif-converter.gif) 

---

## Lessons Learned & Troubleshooting

Several real-world networking issues were resolved during this project:

* **Consistent Cabling:** Discovered that cables on certain Leafs were plugged into the wrong ports (`eth4`/`eth5` instead of `eth2`/`eth3`), which was resolved by standardizing the port schema across the entire topology.
* **Subnets and Gateways:** Ensured that each Leaf advertises a unique `/24` subnet to prevent routing conflicts.
* **OSPF Verification:** Systematically used `show interface brief`, `show running-config ospfd`, and `show ip ospf neighbor` to isolate missing OSPF configurations on `Spine2` and `Spine3`.