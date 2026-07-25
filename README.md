# Enterprise Multi-Data Center Network Architecture with eBGP & High Availability

## 📌 Project Overview
This project features a high-availability, dual-Data Center enterprise network topology designed and configured using **Cisco Packet Tracer**. The architecture models two redundant Data Centers (`DC1` and `DC2`) bridged through an core **ISP Router** running **eBGP** for inter-DC routing, alongside intra-DC dynamic routing, Layer 2 redundancy, and port-level security controls.

---

## 🏗 Network Topology
![Network Topology](./topology.png)
*(Note: Replace `topology.png` with the actual filename of your topology screenshot stored in this repository)*

---

## ⚡ Key Features & Protocols Implemented

* **External BGP (eBGP):** Connects autonomous systems across the WAN (`AS 65100` for DC1, `AS 65200` for DC2, and `AS 65000` for the ISP Provider).
* **OSPF (Area 0):** Provides dynamic intra-Data Center routing between Core Switches and Edge Routers.
* **HSRP (Hot Standby Router Protocol):** Delivers First-Hop Redundancy (FHRP) across Layer 3 Core Switches for active-active DC gateway failover.
* **LACP EtherChannel:** Aggregates dual Gigabit links (`Gig1/0/1` and `Gig1/0/2`) between Core Switches into a logical trunk for bandwidth aggregation and link redundancy.
* **VLAN Segmentation:** 
  * `VLAN 10`: Data Users (`10.10.10.0/24`)
  * `VLAN 20`: DMZ Servers (`10.10.20.0/24`)
  * `VLAN 99`: Management VLAN
* **Access Layer Security:** Port Security with sticky MAC address learning, maximum host restriction, and Spanning Tree BPDU Guard / PortFast configured on Access Switches.

---

## 📊 IP Addressing & Interfacing Scheme

| Device Name | Interface | Configured IP Address | Subnet Mask | Connected To / Role |
| :--- | :--- | :--- | :--- | :--- |
| **ISP-Router** | `Gi0/0/0` | `100.64.1.1` | `255.255.255.252` | `DC1-Edge` (`Gi0/0/1`) |
| **ISP-Router** | `Gi0/0/1` | `200.64.1.1` | `255.255.255.252` | `DC2-Edge` (`Gi0/0/1`) |
| **DC1-Edge** | `Gi0/0/0` | `192.168.10.1` | `255.255.255.252` | `DC1-Core` (`Gi1/0/3`) |
| **DC1-Edge** | `Gi0/0/1` | `100.64.1.2` | `255.255.255.252` | `ISP-Router` (`Gi0/0/0`) |
| **DC2-Edge** | `Gi0/0/0` | `192.168.20.1` | `255.255.255.252` | `DC2-Core` (`Gi1/0/3`) |
| **DC2-Edge** | `Gi0/0/1` | `200.64.1.2` | `255.255.255.252` | `ISP-Router` (`Gi0/0/1`) |
| **PC-DC1** | `Fa0` | `10.10.10.10` | `255.255.255.0` | Gateway: `10.10.10.1` |
| **DC1-Web-Server** | `Fa0` | `10.10.20.10` | `255.255.255.0` | Gateway: `10.10.20.1` |
| **PC-DC2** | `Fa0` | `10.10.10.20` | `255.255.255.0` | Gateway: `10.10.10.1` |
| **DC2-Backup-Server**| `Fa0` | `10.10.20.20` | `255.255.255.0` | Gateway: `10.10.20.1` |

---

## 🧪 Verification & Testing

### 1. Verification Commands
To inspect the operational status of BGP, OSPF, and HSRP, execute the following commands in the CLI of respective devices:

```text
# Verify eBGP Peering status on Edge Routers
DC1-Edge# show ip bgp summary

# Verify OSPF Neighbors on Core Switches
DC1-Core# show ip ospf neighbor

# Verify HSRP Active/Standby status on Core Switches
DC1-Core# show standby brief

```

### 2. End-to-End Connectivity

To verify inter-DC reachability across BGP, run a traceroute from host `PC-DC1` to `PC-DC2`:

```bash
PC-DC1> ping 10.10.10.20
PC-DC1> tracert 10.10.10.20

```

---

## 💻 How to Run

1. Clone this repository or download the `.pkt` file.
2. Open the project in **Cisco Packet Tracer 8.0** or later.
3. Allow a few seconds for BGP and OSPF adjacencies to converge (or click **Fast Forward Time**).
